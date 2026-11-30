# Integration verification

The experiment asks whether switching context reduces nuisance shutdowns at matched fault-intervention performance. These are proposed acceptance criteria. Report measured outcomes separately from design targets.

## Evidence gates

| SS-001 gate | Evidence required |
| --- | --- |
| G0 · Access and tools | Lab access, instruments and a reproducible exact-part reference build. |
| G1 · Wiring and logic | Revision-specific pin mapping, I/O rail and loopback checks, default inhibit, latch and clock-loss tests. |
| G2 · Analog | Calibrated sensing, threshold uncertainty, timing and recovery. |
| G3 · Limited power | Reviewed operating envelope and independent cutoff, with measured gate, current and voltage behavior. |
| G4 · Context | Development-set rules, overlapping signatures, conservative ambiguity handling and closed timing. |
| G5 · Capture and AMP | Time-aligned samples, declared gaps, correct DDR ownership and complete archives under Linux, queue and network stress. |
| G6 · Campaign | Frozen builds, calibration and rules, a preregistered comparison and complete outcome accounting. |
| G7 · Release | Clean build, repeatable hardware demo, results and limits, and the [contest package](contest.md). |

## Comparison and reporting

Use the same bench, sensing, fixed emergency limits and drivers for three arms: tuned thresholds, tuned thresholds with hysteresis/deglitch/edge blanking, and the contextual logic. Tune on development data and freeze configurations before testing. The target is at least 1,000 valid held-out physical load steps and 1,000 valid held-out bounded fault pulses. Keep attempts and exclusions traceable. Preserve ground truth in campaign records and outside the classifier inputs.

Report benign continuation, fault intervention and unresolved shutdown separately. An unresolved shutdown during a legitimate load step counts as a nuisance shutdown. Record misses, late actions, emergency overrides and missing captures. Measure the external and FPGA emergency paths separately and correlate scope timing with event IDs, versions and calibration. If the contextual arm fails to produce a reproducible benefit at matched fault action and physical limits, report that outcome.

Retain requirement and test IDs from SS-001. Record the reviewed date, owner, build and calibration revision and evidence link with each gate closure. Link large waveforms and campaign exports from the results section when they exist.

## Sources

- [SS-001 rev 0.2, §§18–20, 26–27](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, p. 4](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
