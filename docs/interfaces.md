# System interfaces

These are proposed implementation contracts. Preserve the SS-001 requirement IDs when adding detail. Update the matching implementation and verification references when a contract changes.

## Power electronics and FPGA

The analog front end supplies warning and fixed emergency comparator outputs and the ADC stream. The fabric supplies PWM, switch permission and a heartbeat. The independent external latch can inhibit both drivers with no CPU or fabric clock. Bare-metal configures the warning DAC only while inhibited.

The Rev B proposal allocates 26 J26 signal positions with on-kit stimulus control and 24 with off-kit stimulus. Neither count is a released pinout. O04 and O09 require the delivered kit revision, schematic-to-package mapping, voltage compatibility, ADC timing, and loopback. Check that reassignment preserves the console, Ethernet and storage used by software.

## FPGA and MSS

Use FIC3/APB for control and status, a capture interrupt for event service, FIC0 for DMA control and FIC2 for DMA payload writes to reserved DDR. The register base address and final DDR mapping are open. The bare-metal service owns safety writes. Linux requests changes through the versioned IHC mailbox and consumes completed records. Verify hart, peripheral and DMA access restrictions as part of O13.

## What crosses into software

The fabric keeps a ring of recent samples in on-chip RAM and exports **events**, not a live firehose.

Proposed capture:

- 4 channels, 16-bit, 1 MSPS, common sample index: `I_dc`, `I_load`, `V_bus`, `V_sw`
- Raw frame is 8 bytes, little endian: `I_dc`, `I_load`, `V_bus`, `V_sw` as ADC codes
- Continuous raw rate is 8 MB/s, but that stream stays in the fabric ring
- Ring is 128 KiB, about 16,384 frames, about 16 ms
- One event is 8 ms before the trigger and 8 ms after: 8,000 + 8,000 frames = 128,000 raw bytes
- Engineering units (milliamps, millivolts) are applied from calibration metadata. The file keeps the raw codes

While the ring is frozen for export, a second event cannot get a full waveform. The campaign runner has to wait until capture is ready again. A missed waveform still leaves a sticky cause, a timestamp, and a loss counter. Silence is a bug.

DDR queue (target integration, after local capture works):

- 64 MiB carveout, hidden from Linux's general allocator
- Candidate slot size 160 KiB, on the order of 400 slots after headers
- Descriptor states: `FREE → WRITING → COMPLETE → READING → FREE`, plus an error state
- `COMPLETE` is published only after the payload and checksum are finished
- A full queue drops the new waveform and keeps the events already complete
- DDR is volatile. Power loss drops anything not yet on eMMC. eMMC shares its interface with the SD slot, so do not assume both are available at once

**Cache.** FIC2 writes DDR behind the CPU caches. The recorder region has to be mapped uncached, or software has to do explicit cache maintenance, or Linux will display a stale or torn waveform. This is a classic AMP bug and it will look like "the FPGA sent garbage."

**64-bit values.** Timestamps, event IDs, and frame counters are split across two 32-bit registers. Use the snapshot request/ack pair (`SNAPSHOT_REQ` / `SNAPSHOT_ACK` plus the latched words). A plain double read can tear.

## Register contract you will program against

Offsets below are a **proposed** APB block. The physical base address is open and must not collide with the reference design. Registers are 32-bit, little endian. Writes that change behavior are allowed while disarmed. Linux's view of this block is read-only status. File permissions are not the isolation mechanism; PMP/MPU and the boot configuration are. APB itself does not say which core issued a transaction, so isolation has to be proven in the memory map and then tested by trying to bypass it.

Commands are codes, not a bit that turns the gate on:

| Code | Command | Effect |
| --- | --- | --- |
| `0xA5C30001` | ARM | Accepted only from READY, with a valid config, healthy sources, and capture ready for the selected mode |
| `0xA5C30002` | DISARM | Revokes permission to switch |
| `0xA5C30003` | CLEAR_TRIP | Does not arm, does not erase the record, does not clear a fault that is still asserted |
| `0xA5C30004` | SELF_TEST | Power path stays inhibited |

Configuration is a shadow set plus `CONFIG_COMMIT`. Success bumps `APPLIED_REVISION`. Rejection leaves the live config untouched. "Bare-metal accepted the mailbox message" is not "the fabric is running the new thresholds." DAC settling is part of the apply result. Return the applied revision.

The protection state machine, as software sees it: `RESET_INHIBIT → DISARMED → SELF_TEST → READY → ARMED_NORMAL`, then `OBSERVE` while a deadline runs, then either `GUARDED_CONTINUE` or `SHUTDOWN` / `FAULT_LATCHED`. Software may request arm from READY. Software may disarm. Software may start the clear sequence only when permission is already low and sources are healthy.

Status worth surfacing on day one: `STATE`, `TRIP_CAUSE` (first cause kept, later causes accumulated), `DECISION_STATUS`, `DECISION_LATENCY_TICKS`, `HEALTH_STATUS`, `RECORDER_STATE`, `RECORDER_FLAGS`, `CAPTURE_LOSS_COUNT`, `DDR_FREE_SLOTS`, `APPLIED_REVISION`, `CALIBRATION_ID`, build IDs. Interrupt ack does not clear the protection latch.

A separate indexed block will hold calibration coefficients and rule tables. Its layout is open (O14). Do not invent a second config path beside commit.

## Event file

One versioned binary waveform plus a JSON manifest (exact header packing is open, O14). Fields the viewer and the campaign log both need:

- Identifiers: `event_id`, and campaign/shot IDs that are **ground truth**. Those labels must never be fed back into the decision logic as features.
- Versions: RTL build, firmware build, software build, rule revision, calibration id, envelope revision. A decision that cannot name these is not reproducible.
- Time: trigger tick, decision tick, inhibit tick, first aperture tick, sample period (candidate 200 ticks at 5 ns = 1 µs).
- Outcome: first cause, accumulated causes, decision class, requested action, applied action. Inference and what the pins actually did are separate fields.
- Quality: feature validity and age, capture flags (short prehistory, gap, truncation, overflow), transport errors, loss count. Unknown backup-protection status is stored as unknown.
- Payload: raw channel order, scale and offset, actual pre/post counts, checksum.

Parser limits reject oversized headers before allocating. An incomplete file must not show up as a finished waveform. The checksum catches accidents, not an attacker.

## Sources

- [SS-001 rev 0.2, §§6 and 11–16](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, pp. 1 and 3](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
