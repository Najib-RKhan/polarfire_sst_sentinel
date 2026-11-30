# SST Sentinel

SST Sentinel is a Track 2 entry in the [PolarFire FPGA Design Contest 2026](https://www.microchip.com/en-us/campaigns/polarfire-fpga-design-contest). The proposed prototype is a 48 V SiC half-bridge with real-time protection and event recording on a PolarFire SoC Icicle Kit. The fabric decides whether a transient can ride through. Bare-metal firmware owns safety configuration, and Linux archives and displays events after the hardware acts.

The working design starts from SS-001 rev 0.2 (October 2, 2026) and incorporates clarifications from the October 4 proposal. The numerical goals are design targets awaiting verification. See [system architecture](docs/architecture.md) for scope and source precedence.

## Repository layout

The [project bill of materials](BOM.md) tracks hardware, delivery status, and estimated and actual team expenses.
The [shared design decisions](docs/decisions.md) page tracks open questions and the evidence needed to settle them.

| Area | Design documentation | Research |
| --- | --- | --- |
| Power electronics | [Power stage, sensing, gate drivers and independent inhibit](power-electronics/docs/design.md) | [Icicle Kit electrical interface](power-electronics/docs/research/icicle-kit-interface.md) and [component candidates](power-electronics/docs/research/components.md) |
| FPGA | [Protection RTL, timing, recorder and programming](fpga/docs/design.md) | [Icicle Kit references and implementation checks](fpga/docs/research/icicle-kit.md) |
| Embedded software | [HSS, bare-metal service, Linux, dashboard and host tools](embedded-software/docs/software-boundary.md) | [AMP bring-up and event transport](embedded-software/docs/research/amp-bring-up.md) |
| Shared `docs/` | [Architecture](docs/architecture.md), [interfaces](docs/interfaces.md), [verification](docs/verification.md) and [contest](docs/contest.md) | Evidence is linked from its owning document |

Implementation lives beside each subsystem's `docs/` as it arrives. Expected homes are `power-electronics/hardware/` for schematics and PCB sources, `fpga/rtl/` and `fpga/constraints/` for fabric sources, and `embedded-software/{firmware,linux,host}/` for software. Keep subsystem tests beside their implementation and use shared verification for integrated acceptance.

See [AGENTS.md](AGENTS.md) for documentation and contribution rules.
