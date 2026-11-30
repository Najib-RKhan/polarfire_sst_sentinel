# Sensing and threshold component research

| Component | What the sources establish | Design status |
| --- | --- | --- |
| TLV3501 | The October 4 proposal names this fast comparator as a candidate. SS-001's delay allocation depends on overdrive and test conditions. | Compare with alternatives using the actual input ramp, recovery, output compatibility and path timing. |
| TLV3601 / TLV3602 | The Drive library contains the TI TLV360x datasheet. The earlier software note listed these as candidates. | Alternative. The datasheet's nominal delay cannot establish bench latency. [TI TLV3602 datasheet](https://www.ti.com/lit/ds/symlink/tlv3602.pdf) |
| MCP6561 family | The Drive library includes a push-pull comparator reference. SS-001 notes its slower typical delay. | Reference candidate. Fit to the emergency budget remains unverified. [Microchip MCP6561](https://www.microchip.com/en-us/product/MCP6561) |
| MCP4728 | Quad I²C DAC for programmable warning thresholds. The Drive filename says `mcp4278`, while Microchip DS22187E identifies the device as MCP4728. | Candidate. Review settling, startup output and approved limits. The emergency reference has independent authority. [Microchip MCP4728](https://www.microchip.com/en-us/product/MCP4728) |
| ADS9224R | The proposal shows two dual-channel devices for the four recording channels. | Candidate pending analog and digital interface validation under O09. |

Update this note with comparators under review, applicable test conditions and measured evidence. Record the reviewed selection in the [power design](../design.md).

## Sources

- SS-001 rev 0.2, §§5 and 28
- October 4 proposal diagram, p. 3
