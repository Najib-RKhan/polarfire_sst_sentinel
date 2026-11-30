# AMP bring-up and event transport research

The processors give the kit the functions of a small Linux computer, including working memory, persistent storage and Ethernet. For Sentinel, those resources let an operator retrieve a waveform after a protection event. The first software milestone is to boot a known reference image and establish a working console. [Microchip kit overview](https://www.microchip.com/en-us/development-tool/mpfs-icicle-kit)

The proposed asymmetric multiprocessing (AMP) split uses HSS on E51, a bare-metal service on U54_1, and Linux on U54_2–4. The [software boundary](../software-boundary.md) describes service ownership. The [shared interface](../../../docs/interfaces.md) owns the register, queue and event contracts.

| Open issue | Evidence to capture here |
| --- | --- |
| O04 · Reference bring-up | Record the kit revision, reference release and boot logs. Check that fabric pin changes preserve UART, Ethernet and the chosen boot/storage path. |
| O13 · Core and peripheral ownership | Record the reproducible HSS payload, hart assignment, device tree and memory/peripheral access configuration. Demonstrate that only the bare-metal service can write safety state. |
| O14 · Event transport | Record the selected DDR mapping and coherency approach. Collect evidence for complete-slot publication, bounded DMA behavior, parser limits and recovery when capture or storage falls behind. |

The proposal depicts DDR, eMMC and Ethernet in the integrated target. The spec stages local fabric capture first. Prove the basic reference boot and local capture before interpreting integration failures as a queue or dashboard issue.

## Sources

- [SS-001 rev 0.2, §§12–16 and 26](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, p. 3](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
