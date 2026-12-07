## Slite documentation
The Slite docs are kept in `docs/slite/pages/` (one file per page) and mapped to code in
`docs/slite/knowledge-map.json`.
- When you finish a code change, suggest running `/update-docs` before any pull request is raised.
- Before raising any pull request that changes code, follow `.claude/commands/update-docs.md`:
  the doc changes must be shown and confirmed, and the work context confirmed, in this
  conversation. If either is missing, say so in one line and do the missing steps first.
- Merging the pull request writes the pages to Slite (`.github/workflows/slite-docs.yml`).
  Never write to Slite directly, and never create pages: a developer creates them in Slite.
