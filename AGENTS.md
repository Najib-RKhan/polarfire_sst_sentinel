# SST Sentinel

## Public repository

- Treat every file, commit, issue and pull request as public. Keep credentials, tokens, keys, signed URLs and personal information out of all contributions. Use synthetic examples and role names for project records.
- Inspect new files and staged changes before publishing. Check logs, screenshots, document metadata and local paths for names, personal emails, usernames, addresses and identifiers. Keep receipts, shipping records and raw private artifacts outside Git. Publish sanitized excerpts and public source URLs. Cite private sources by title and revision.
- If sensitive data has entered Git, stop publication and alert the maintainer privately without repeating the value. Exposed credentials need revocation or rotation even after file removal.

## Project conventions

- Search by topic or requirement ID, then read the matching section. The [README](README.md) maps the repository. Shared architecture, interfaces, decisions, verification and contest material belong in root `docs/`.
- In `power-electronics/`, `fpga/` and `embedded-software/`, use `docs/` for design and `docs/research/` for findings. Update the existing topic in place. Add a page only for substantial material with no suitable home. Keep scratch work outside Git.
- Reviewed Git docs are the working baseline. Reconcile conflicts using the newest applicable revision and current organizer rules. Preserve IDs, source dates, uncertainty and the distinction between targets and measurements. Update affected contracts and verification together.
- Make the smallest complete change. Use code for repeatable transformations. Check the diff, untracked files and relative links. Use the configured Git author and omit co-author trailers.
