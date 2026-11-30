# System architecture

SST Sentinel tests whether two current observations and switching context can reduce unnecessary shutdowns at matched fault protection. The demonstrator is one 48 V SiC half-bridge. Solid-state transformers and 800 V data-center power motivate the design. The prototype scope is the 48 V bench and the connected Icicle Kit viewer.

## Protection, recording and control

```mermaid
flowchart LR
    P["48 V half-bridge"] --> S["Analog sensing"]
    S --> C["Fast comparators"]
    C --> A["A · External emergency latch"]
    C --> B["B · FPGA emergency trip"]
    C --> D["C · FPGA contextual decision"]
    B --> O["FPGA PWM and permit"]
    D --> O
    A --> G["Gate drivers"]
    O --> G
    G --> P
    S --> R["R · ADC and fabric recorder"]
    D --> R
    R --> Q["Reserved DDR queue"]
    Q --> L["Linux archive and viewer"]
    L -. mailbox request .-> F["Bare-metal configuration"]
    F -. validated configuration .-> O
```

| Path | Responsibility | Proposed target |
| --- | --- | --- |
| A | External latch and watchdog can independently inhibit both drivers. | Under 200 ns from comparator input crossing to driver-inhibit recognition. |
| B | Sticky FPGA emergency trip overrides contextual decisions. | Same endpoint as A. Verify separately. |
| C | Fabric checks warning crossings and PWM state against bounded rules. Invalid, ambiguous or expired evidence shuts down. | At most 1 µs from warning crossing to FPGA decision. A physical guard can shorten the wait. |
| R | Capture four synchronized raw channels, correlate digital markers and export when ready. | 1 MSPS per channel and 8 ms before plus 8 ms after the primary trigger when ready. Busy-period coverage is reported explicitly. |

Scope measurements distinguish path latency, physical gate turn-off and fault-to-safe-current. Software, DDR service, storage and Ethernet sit outside protection timing. The [system interfaces](interfaces.md) define the handoffs, and [verification](verification.md) defines what evidence supports each claim.

The required prototype includes local capture, bare-metal control and the connected viewer. SS-001 stages the complete DDR queue, eMMC persistence and AMP stress demonstration as target integration. Soft turn-off and calibrated replay are optional. The proposal depicts the target integrated system.

## Source precedence

- Use the October 4 submission-folder diagram and Project Overview for the current proposal intent. The working Rev B PDF and the submission-folder copy are byte-for-byte identical. The October 3 mock and earlier one-page diagram are useful for historical context.
- Use SS-001 rev 0.2 for detailed proposed engineering requirements where later sources do not explicitly revise them. For example, the latest diagram clarifies that J26 has separate 26-position and 24-position variants. Its TLV3501 selection is still labeled candidate. A copied PDF, planning estimate or illustrative waveform does not close a design decision.
- Maintain engineering decisions in the owning Git page. Record the source revision, reason and any affected requirement IDs when resolving a conflict. Keep questions with insufficient evidence open. The [contest page](contest.md) tracks organizer requirements separately.

## Sources

- [SS-001 rev 0.2 engineering specification, October 2](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram in the submission folder](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
- [Rev B working diagram](https://drive.google.com/file/d/1BhLBgPq3l8x-O_VmsyD07SeUtTwcEuww/view)
- [October 4 Project Overview](https://docs.google.com/document/d/1G27aqujVvOzs9bKqfjdaUtT7XLPhhXpfu0xVjsceilQ/edit)
- [Innovation and Expected Impact](https://docs.google.com/document/d/1koZ8ofN1NPonD4qUJLZAlMJ48hDH04ExIt4RwVFEBdM/edit)
- [Project glossary](https://docs.google.com/document/d/11SslHYJpnwEKt5_YOGyrdMPg1CKW_LIsZMeoIMurW3w/edit)
