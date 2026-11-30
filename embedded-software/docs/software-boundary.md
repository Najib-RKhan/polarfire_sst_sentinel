# System idea and the software boundary

This is the working map for the embedded and Linux side. It follows engineering spec SS-001 rev 0.2 (2 Oct 2026). Numbers below are **targets or proposals**. None of them have been measured on hardware yet.

Team split in the spec: **PE** owns the power stage and shares the FPGA work. **ES** owns embedded software and shares the FPGA work. If you are taking the software seat, sections 12–16 of the spec (recorder, cores, registers, event files, dashboard) are your contract. Several FPGA tasks are still assigned to ES as well; those are called out at the end so they do not disappear.

## What the project is trying to prove

AI racks are moving toward 800 V DC. The switches in those converters are SiC MOSFETs. A real short circuit can destroy one in a few microseconds. A healthy GPU load step can look similar for a moment: current jumps, then it is supposed to keep running. A threshold on current alone cannot tell those apart. Trip too early and you drop a rack of compute. Trip too late and you lose the switch. Trip with no record and nobody knows whether it is safe to turn back on.

SST Sentinel does **not** build an 800 V converter or a solid-state transformer. It builds a **48 V laboratory stand-in**: one SiC half-bridge, two current measurements in different places, and a record of what the protection logic saw.

The experiment is: at the same fault-catch rate as a well-tuned fixed threshold, can extra context (how fast the current rose, which switch was on, whether the two current paths agree) let more real load steps ride through, while every unclear case still shuts down.

Three outcomes are reported separately. They are not the same thing:

| Decision | What it means | What the hardware does |
| --- | --- | --- |
| Benign / ride-through | Evidence fits a tested safe envelope | Switching continues, for a limited time, under the emergency ceiling |
| Fault | Evidence supports a real abnormal path | Shut down |
| Unresolved | Stale, missing, contradictory, or the deadline expired | Shut down anyway |

An unresolved shutdown on a healthy load step counts as a nuisance trip. It is a safe choice and a wrong diagnosis. The dashboard has to show that difference. Safe ambiguity is not presented as "we found the fault."

## The two paths, and where software enters

Everything fast happens in analog hardware and in the FPGA fabric (the programmable-logic half of the chip). The processors never sit on the path that turns the gates off.

```text
48 V half-bridge
    │
    ▼
Analog front end
    │
    ├── 6 comparators (3 per current path) ──► FPGA fabric
    │         warning levels from a DAC              │
    │         emergency level from a fixed reference │  decision in < 1 µs target
    │                                                │  emergency trip < 200 ns target
    │                                                ▼
    │                                         gate inhibit / PWM
    │                                         (external latch still wins if the FPGA is dead)
    │
    └── 4-channel ADC at 1 MSPS ──────────► fabric sample ring (on-chip RAM)
              I_dc, I_load, V_bus, V_sw              │
                                                     │ one frozen event, DMA
                                                     ▼
                                              reserved DDR slot
                                                     │
                              bare-metal core ───────┤  only software allowed to
                              (configure, arm, IRQ)  │  change safety state
                                                     ▼
                                              Linux on the other cores
                                              archive to eMMC, Ethernet dashboard
```

**Transition 1 — pins, not software.** Comparator outputs, ADC serial data, PWM, and the inhibit line are FPGA pins on the Icicle Kit's 40-pin header (J26). Linux never samples these. A dead processor, a stalled network stack, or a full disk must leave this path alone. That is requirement SYS-005.

**Transition 2 — fabric to bare-metal.** This is the first software boundary.

- Control and status registers on an APB bus through FIC3. Bare-metal reads and writes them.
- An interrupt when an event is captured. Servicing that interrupt moves records. It does not make the trip decision.
- DMA (FIC2) copies a finished waveform from on-chip RAM into a reserved region of the 2 GB LPDDR4. The CPU does not copy those bytes one by one.

**Transition 3 — bare-metal to Linux.** Linux asks for configuration changes over a versioned mailbox (Microchip IHC, inter-hart communication). Bare-metal checks the request and is the only core that writes safety registers and the DAC. Linux reads a separate read-only status view and consumes DDR slots whose descriptor says the record is complete. Ethernet and the web dashboard sit on this side of the line.

There is also a slow I2C bus to the DAC that sets warning thresholds. That bus is configuration. It is never part of a microsecond decision. Bare-metal owns it.

## Who is allowed to do what

Priority is fixed. A lower layer cannot override a higher one.

| Priority | Who | Allowed to |
| --- | --- | --- |
| 1 | External trip, device fault, rail failure, external watchdog | Force gates off even if every processor is dead |
| 2 | FPGA sticky emergency, or an unsafe / expired decision | Revoke permission to switch and latch it |
| 3 | FPGA contextual decision, inside tested limits | Keep PWM running, or request a shutdown profile that has been validated |
| 4 | Bare-metal on U54_1 | Disarm, configure, request arm. Cannot override a live fault |
| 5 | Linux, dashboard, test PC | Ask and observe. No safety-register ownership |

"Arm" means switching is allowed only after rails, clocks, references, self-test, and configuration have passed. Power-up is inhibited. Thresholds change only while disarmed. A trip stays latched until an explicit clear, and clear does not arm and does not erase the event record. There is no automatic restart in the required prototype.

The external emergency comparator uses its own fixed reference so a software bug or a DAC failure cannot raise the "shut down now" level.

## The chip, from the software seat

PolarFire SoC on the Icicle Kit is one part with two worlds:

- **Fabric.** Custom logic plus Microchip IP (clocks, RAM, FIFOs, DMA, buses). Protection clock target is 200 MHz, so one tick is 5 ns. If timing does not close, the clock slows down and every deadline in the software-visible ABI has to be recomputed.
- **MSS (microprocessor subsystem).** Five 64-bit RISC-V cores, DDR, Ethernet, storage.

| Core | Spec name | Software |
| --- | --- | --- |
| Monitor | E51 | Microchip HSS (Hart Software Services). Boots the chip and loads the other cores |
| Application | U54_1 | Bare-metal. Safety configuration, DAC, arm/disarm, event IRQ, DMA control, calibration |
| Application | U54_2, U54_3, U54_4 | Linux. Archive, network, dashboard, campaign I/O |

This split is AMP (asymmetric multiprocessing): different cores, different software, one chip. The Linux hart mask must leave U54_1 out. HSS is what actually enforces that at boot. The exact HSS payload, memory map, and peripheral ownership are still an open decision (O13). Bringing up "Linux on the Icicle" from the reference design is the first software milestone, and then that reference design gets edited so our pins and our core split still boot.

Two heartbeats exist, and they are different:

- Fabric heartbeat toward an **external** watchdog. Candidate period 10 µs, timeout 100 µs. This is hardware health. A stopped FPGA clock inhibits switching.
- Bare-metal heartbeat into a fabric register. Candidate period 10 ms, timeout 100 ms. If the safety core wedges, hardware revokes permission. This is not the external watchdog.

Linux failing to boot must leave the converter inhibited, with bare-metal still able to report why.

## Interfaces

The [shared interface contract](../../docs/interfaces.md) owns the capture handoff, register semantics, and event schema. Use it when implementing the firmware service, Linux broker, or viewer.

## Linux and the dashboard

| Piece | Job |
| --- | --- |
| Bare-metal service | Configure while disarmed, apply a checked revision, self-test, arm/disarm, service IRQs, run the queue |
| Linux broker | Take `COMPLETE` records, write the archive, report health and loss counters. No safety ownership |
| Web dashboard | Event list, waveform, markers for trigger / decision / inhibit, class, action, reason, validity, build and calibration IDs, completeness flags |
| Status API | Health, queue, builds. Units and schema version on every response |
| Command API | Disarm, configure, self-test, arm, forwarded to bare-metal. States are accepted, applied, or rejected |
| Campaign runner | Run an approved shot list, check ready/health, interlock the shot, attach ground truth and the scope file, enforce cooldown, keep every outcome including failures |
| UART console | Health and configuration when the network or the browser is down |

Rules that are easy to violate from a normal web app:

- Page load, reconnect, or a disconnected browser does not arm, disarm, or change a threshold.
- A safety-changing request is an explicit operator action with state checks.
- The UI says whether a number is a design target or a measurement, and whether a trace is recorded or an illustration.
- Gaps are drawn as gaps. Unresolved decisions are visually obvious.
- Polling and streaming are rate-limited so logging cannot starve the bare-metal control service.
- Apply, reject, and the reason go to an audit log tied to the revision.

The host PC is a viewer and a place to keep scope files. It is not a fourth protection layer.

## What you have to know about the hardware without designing it

You do not need to write Verilog to use the record correctly. You do need these facts, because they show up as flags and as wrong-looking waveforms.

- **Two currents.** `I_dc` is on the supply side. `I_load` is on the load side. During freewheel (both switches off, current in the body diode) one of them can read near zero while the other still carries current. A mismatch is information. It is not automatically a sensor failure.
- **`V_sw` is the switching node.** It slams between 0 V and the bus every cycle. It is not a ground-referenced voltage a normal probe or amp can touch. The record's scale/offset for this channel will look odd. That is expected.
- **Comparators make the fast decision. The ADC explains it afterward.** The 1 µs decision does not wait for a fresh multi-sample derivative. ADC slope in the file is a microsecond-scale feature. Comparator slope is the nanosecond-scale one, stored as an interval with a validity flag. Software may convert that interval to A/µs for display. The fabric compares intervals with multiplies so it does not need a divider on the critical path.
- **Emergency always beats a "looks benign" result.** If both fire, the record should show emergency as the applied action.
- **Blanking and recovery.** Right after a switching edge, or while an amplifier is recovering from saturation, samples can be marked invalid. Those samples stay in the file. They do not get interpolated into "measured" evidence.
- **Shutdown is not the end of the story.** Current and voltage overshoot continue after the logic trips (`V = L di/dt`). "Fault-to-safe-current" is a separate, longer number from the <200 ns logic path. The dashboard should not label decision latency as "the current was gone."
- **J26 pinmux can break Linux.** The Icicle reference design already routes UART, QSPI, and I2C through some of these header pins. Reclaiming them for comparators and ADC lanes has to leave eMMC, Ethernet, and the console working, or the software seat has no machine to boot. That check is IO-002 and IO-003, owned by ES, and it happens before any custom board is ordered.

Candidate parts (they can change): TLV3501 comparators in the Rev B proposal, MCP4728 DAC, ADS9224R ADCs, OPA356 amplifier, ADuM110N isolator, a Microchip 700 V SiC MOSFET run at 48 V. See [component research](../../power-electronics/docs/research/components.md) for comparator alternatives and the BOM decision.

## Build order that matches the spec

Local capture in on-chip RAM comes before DDR export. DDR export comes before "Linux shows a waveform." Optional features (soft turn-off, a replay DAC, oscillation diagnosis) wait until the required prototype works.

| When | Software-side work |
| --- | --- |
| Oct–Nov 2026, before the kit | Boot the exact reference release you will fork. Plan hart mask, DDR regions, and which reference pins you must not steal. Start a golden model for calibration math so later RTL and Python agree |
| 30 Nov – 18 Dec 2026 | Loopback on the real header. Capture logic. Bare-metal / AMP skeleton. Gates still forced off |
| 19 Dec 2026 – 17 Jan 2027 | Recorder integrated with real ADC samples. Rules still bounded |
| 18 Jan – 7 Feb 2027 | DDR queue, Linux archive, small dashboard. This is the connected-viewer milestone |
| 8 Feb – 7 Mar 2027 | Campaign automation, outcome accounting, software stress (stall Linux, fill the queue, pull the network) |
| 8–27 Mar 2027 | Feature freeze, clean build, README, disclosures, video |

Gate G5 in the spec is the software acceptance gate: raw-channel time order, pre/post capture, DDR ownership, archive completeness, the bare-metal/Linux split, and stress tests. G7 is the contest package.

## Open decisions that block software

Do not silently pick these. Each one needs a recorded close (date, reviewer, build, calibration id).

| ID | Decision | Why it blocks you |
| --- | --- | --- |
| O13 | AMP, peripherals, PMP/MPU | Which core runs Linux, which devices it can see, and whether a root process can poke safety registers |
| O14 | DDR addresses, slot layout, event ABI | The file format, the checksum, and the parser tests |
| O12 | 200 MHz and resource map | Tick-to-nanosecond conversion and every latency field |
| O09 | ADC protocol and reset | Frame association, gap flags, what "invalid pipeline" means in the file |
| O04 | Exact kit revision and pin constraints | Whether Ethernet, eMMC, and UART survive the pinmux |
| O02 | Portal deadline and file names | Contest admin, shared with PE |

## Spec items still assigned to ES that are not "just Linux"

The spec's ES seat also owns a large part of the fabric-facing logic: ADC serial mode, recorder state machine, DMA bounds, the golden fixed-point model, and cocotb (or equivalent) tests of the register and mailbox behavior. PE shares FPGA integration. If your scope is bare-metal plus Linux only, agree that split explicitly with PE before the December milestone, and keep a single versioned integration branch so pin constraints and the device tree cannot drift apart.

The tests that will fall on this side either way:

- Mailbox rejects a bad range, a bad state, and any attempt to arm by writing around bare-metal (V-S12).
- Shadow commit applies atomically and only while disarmed (V-S06).
- DMA stays inside the carveout and does not publish `COMPLETE` early (V-S09).
- 64-bit snapshots do not tear (V-S11).
- Linux stress and a pulled cable leave thresholds, arming, and deadlines unchanged (SW-003, SW-004, K09, K13).

## Source documents

[SS-001 rev 0.2, §§12–16 and 26](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view) defines the proposed software baseline. The [October 4 proposal diagram](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view) clarifies the J26 variants tracked in the [interface contract](../../docs/interfaces.md).
