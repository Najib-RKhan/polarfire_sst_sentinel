# Power electronics design

Power electronics owns the 48 V SiC half-bridge, driver and inhibit circuitry, analog front end, lab fixtures and physical measurements. The design is proposed under SS-001 rev 0.2.

| Area | Design responsibility |
| --- | --- |
| Power stage and test fixture | One protected half-bridge, ordinary load and load-step branches, and a bounded fault branch. Verify which switches and current sensors each test current actually passes through. |
| Gate drive | Isolated high- and low-side drivers with local device protection, default inhibit, and an independent latch and watchdog. Verify the complete path to both drivers. |
| Fast sensing | Observe `I_dc` at the DC-link-to-bridge feed and `I_load` at the normal load path. Each path has two programmable warning levels and one fixed emergency level. |
| Waveform sensing | Condition `I_dc`, `I_load`, `V_bus` and `V_sw` for synchronized ADC capture. Characterize gain, offset, recovery and timing. |
| Physical limits | Review the operating envelope and turn-off measurements before power tests or guarded continuation. Keep the independent emergency authority active. |

The proposal illustrates a fault branch that can bypass the load shunt. Sensor agreement is insufficient by itself. Some faults traverse both observations and can overlap legitimate transients. Validate current paths and uncertainty on the real bench before relying on that distinction.

## Open decisions

| SS-001 ID | Closure evidence |
| --- | --- |
| O03 | Confirm lab access and instrument models. |
| O05–O06 | Select and characterize the gate driver, emergency response, sensing topology and amplifier. |
| O07–O09 | Establish threshold and reference uncertainty, independent latch/watchdog behavior, and ADC input transfer and timing with the FPGA workstream. |
| O15 | Review and freeze the physical operating envelope, instrumentation and independent cutoff before the associated campaign. |
| O17–O18 | Soft turn-off and calibrated replay remain optional and require their own evidence. |

See [component research](research/components.md), [system interfaces](../../docs/interfaces.md) and [verification](../../docs/verification.md).

## Sources

- [SS-001 rev 0.2, §§4–6, 8, 17 and 26](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, pp. 1–3](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
