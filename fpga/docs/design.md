# FPGA fabric design

The FPGA implements deterministic protection, waveform acquisition and the hardware side of the MSS interface on the PolarFire SoC Icicle Kit. Power electronics and embedded software share fabric integration.

| Area | Design responsibility |
| --- | --- |
| Protection RTL | Capture warning edges, track switching context and feature validity, enforce the physical guard and decision deadline, and implement sticky emergency priority over contextual permission and PWM. |
| Clock, reset and I/O | Define clock domains, synchronize input crossings, preserve default inhibit through reset, and derive constraints from the delivered kit. Use the [J26 interface notes](../../docs/interfaces.md#power-electronics-and-fpga). |
| Acquisition and recording | Receive four ADC channels, correlate frames with fabric timestamps and digital events, and hold a primary capture in on-chip RAM before enabling bounded DMA export. Count and report secondary capture loss. |
| Fabric/MSS integration | Implement register semantics, interrupts, and DMA bounds from the [shared interface contract](../../docs/interfaces.md#fpga-and-mss). |
| Build and programming | Pin the Libero, IP and reference-design versions. Document the reproducible build, timing and CDC evidence, constraints and Icicle programming procedure when established. |

Bring up local capture and check protection independently before adding the DDR path. The 200 MHz protection domain and 5 ns tick are targets pending routed timing (O12). If the clock changes, update the tick conversions and deadline contracts together.

O04 covers kit and constraints, O09 covers ADC interface and recovery, and O10 covers rule tables, feature ages and guard bounds. See the [Icicle Kit research](research/icicle-kit.md) and [verification](../../docs/verification.md).

## Sources

- [SS-001 rev 0.2, §§6–12, 14, 21 and 26](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, pp. 1–3](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
