# SST Sentinel repository instructions

## Work in the owning area

- Start with [README.md](README.md). Search for the relevant requirement ID, interface name, or topic before opening files. Read the matching sections when the task needs them.
- Use `power-electronics/` for the power stage, sensing, gate drive and independent inhibit, `fpga/` for fabric logic and implementation, and `embedded-software/` for boot, bare-metal firmware, Linux and host tooling. Keep cross-subsystem architecture, interface contracts, integration verification and contest requirements in root `docs/`.

## Maintain the documentation

- Update the existing Markdown section for a topic in place. Merge useful research, corrections and new evidence into the same note. Create a standalone page only for a substantial finding or durable topic that needs its own reference and has no suitable existing home.
- Keep design and implementation guidance in `<subsystem>/docs/`. Keep research and findings together under that same folder in `<subsystem>/docs/research/`. Use relative links to the page that owns a shared detail.

  | Subsystem | Design and implementation | Research and findings |
  | --- | --- | --- |
  | Power electronics | [docs](power-electronics/docs/) | [research](power-electronics/docs/research/) |
  | FPGA | [docs](fpga/docs/) | [research](fpga/docs/research/) |
  | Embedded software | [docs](embedded-software/docs/) | [research](embedded-software/docs/research/) |

- Keep routine task notes, intermediate output and scratch work in the conversation or temporary storage. Link to supplier datasheets, frozen submissions and large evidence artifacts from the relevant section. Commit source files and small fixtures when they are needed to build or verify the project.
- Treat reviewed Git documentation as the working source of truth. During Drive migration, prefer the newest applicable source that explicitly addresses the disputed point. Use revision, date, scope and status to distinguish an update from a copy, illustration or candidate. Follow current organizer rules for contest requirements.
- Preserve requirement and decision IDs. Record source links and revision or date with consequential changes. Label targets, candidates, open decisions and measured results accurately. Flag unresolved conflicts with the evidence needed to close them. Update affected interfaces and verification criteria together.

## Review changes

- Make the smallest complete change. Implement repeatable transformations with code and verify the affected paths. Check the diff, untracked files and relative links before handing back.
- Preserve the configured Git author identity. Keep commit messages free of co-author trailers.
