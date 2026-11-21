# Report contract

Enforced by `tools/check-report.sh --strict` in CI on every PR.

**Title** — `# <App name> — teardown report`

**Identity table** — every row filled; `unknown` is a valid honest value:

| Field | Meaning |
|---|---|
| Target | package / binary / bundle identifier |
| Version | version name + code/build |
| SHA-256 | full 64-hex digest of the analyzed artifact |
| Platform | Android, Windows, ELF, firmware… |
| Method | static / dynamic / both |
| Analyzed | date or `unknown` |
| Tools | what produced the analysis |
| Obtained | where the artifact came from |
| Analyst | who wrote it |

**Sections** — `## What this is`, `## Findings`, `## Layout of this report`,
`## Coverage`, `## Limitations`.

**Coverage rows** — all 13 surface rows, each linked or marked `n/a — <why>`
or `not examined`. Never blank.
