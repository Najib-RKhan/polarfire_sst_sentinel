# Icicle Kit reference research

The kit combines a processor subsystem with programmable logic. For Sentinel, the programmable logic watches incoming signals in parallel, makes the time-critical decision and captures the surrounding samples. Microchip's Libero reference design provides the starting point for connecting that logic to the processors and board pins. [Kit overview](https://www.microchip.com/en-us/development-tool/mpfs-icicle-kit) · [Libero reference design](https://github.com/polarfire-soc/icicle-kit-reference-design)

| Reference | Use |
| --- | --- |
| PolarFire SoC Icicle Kit User Guide, DS60001679E | Identify board interfaces and compare the delivered revision with the project assumptions. [Guide in Drive](https://drive.google.com/file/d/1ooPFV0ndyhI3RHKldPSZtMIChsH3omTn/view) |
| Icicle Kit Rev 1.0 schematics | Trace J26 positions and existing peripheral routing. Check revision before using them for constraints. [Schematics in Drive](https://drive.google.com/file/d/11TC9rn22S-xFEeQS5G1FTHMx5VKlOG8W/view) |
| PolarFire SoC FPGA Board Design Guidelines, DS60001681H | Review I/O standards, power, signal integrity and board-level constraints. [Microchip board design guide](https://www.microchip.com/content/dam/mchp/documents/FPGA/ProductDocuments/UserGuides/PolarFire_SoC_FPGA_Board_Design_Guidelines_User_Guide_VB.pdf) |
| October 4 proposal diagram, p. 3 | Planning allowances are 25,000 logic elements, 32 math blocks and 80 LSRAM blocks. Confirm the complete build, memory packing and timing. [Proposal diagram](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view) |

The proposed single bank needs real memory mapping evidence. The raw sample bank, validity information and descriptors all consume fabric resources. The [shared interface](../../../docs/interfaces.md#what-crosses-into-software) defines the recording shape and reports limited coverage while a capture is busy. Record synthesis and routed results here when the exact-part reference build and project build can be compared.
