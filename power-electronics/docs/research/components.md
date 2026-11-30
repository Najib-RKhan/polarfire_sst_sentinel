# Sensing and threshold component research

| Component | What the sources establish | Design status |
| --- | --- | --- |
| TLV3501 | The October 4 proposal names this fast comparator as a candidate. SS-001's delay allocation depends on overdrive and test conditions. | Compare with alternatives using the actual input ramp, recovery, output compatibility and path timing. |
| TLV3601 / TLV3602 | The Drive library contains the TI TLV360x datasheet. The earlier software note listed these as candidates. | Alternative. The datasheet's nominal delay cannot establish bench latency. [TI datasheet in Drive](https://drive.google.com/file/d/1XrvYAwdDg7QdYONlLBfdKUfYh9ZWNx_t/view) |
| MCP6561 family | The Drive library includes a push-pull comparator reference. SS-001 notes its slower typical delay. | Reference candidate. Fit to the emergency budget remains unverified. [Microchip datasheet in Drive](https://drive.google.com/file/d/1ME6ty5WZedHb81IlDz794dY8lv2-QVeL/view) |
| MCP4728 | Quad I²C DAC for programmable warning thresholds. The Drive filename says `mcp4278`, while Microchip DS22187E identifies the device as MCP4728. | Candidate. Review settling, startup output and approved limits. The emergency reference has independent authority. [Microchip datasheet in Drive](https://drive.google.com/file/d/1PBuj3E44FCXyunFHtY5TEHrpDYcar-NJ/view) |
| ADS9224R | The proposal shows two dual-channel devices for the four recording channels. | Candidate pending analog and digital interface validation under O09. |

Update this note with comparators under review, applicable test conditions and measured evidence. Record the reviewed selection in the [power design](../design.md).

## Sources

- [SS-001 rev 0.2, §§5 and 28](https://drive.google.com/file/d/11rA9AERkesEMwoXHuLPvDYnvJkwX-F72/view)
- [October 4 proposal diagram, p. 3](https://drive.google.com/file/d/1G4NWV5iIAlTMgEF2zxYFcl1SMLZ2jaKP/view)
