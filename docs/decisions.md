# Shared design decisions

Use this register to find open choices that affect multiple workstreams. Start with the kit revision when the board arrives. The revision determines which schematic and pin assignments the team can use.

| Open ID | Question | Evidence needed to decide |
| --- | --- | --- |
| O04 | Which J26 pins can the team use on the delivered kit? | Record the board revision in the [BOM](../BOM.md). Match the schematic to the pin constraints and check the header signals on the board. |
| O09 | How will the FPGA receive and align all four ADC channels? | Confirm the ADC interface, timing, channel alignment and recovery after reset. See the [FPGA design](../fpga/docs/design.md). |
| O10 | Under what conditions can switching safely continue after a warning? | Review the development data, sensing uncertainty and physical limits that bound the decision time. See the [verification criteria](verification.md). |
| O13 | Which processor owns each peripheral and safety register? | Verify the boot configuration and access restrictions for bare-metal firmware and Linux. See the [software boundary](../embedded-software/docs/software-boundary.md). |
| O14 | How does a captured waveform get from FPGA memory to a valid event file? | Agree on the memory layout, slot ownership and file format. Verify a complete transfer and parser behavior. See the [interface contract](interfaces.md). |

When a choice is settled, record the decision and rationale in its owning design page. Update the row with the outcome, review date, reviewer and link to the supporting evidence. Keep the same ID if a board or design revision reopens the question.

The IDs come from [SS-001 rev 0.2, section 26](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view).
