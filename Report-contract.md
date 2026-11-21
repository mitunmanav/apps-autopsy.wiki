# Report contract

Every report README follows the same intake format. `tools/check-report.sh
--strict` runs in CI — an incomplete report cannot merge.

## The toe tag (identity table)

Every report leads with a table identifying the body. Fill every row —
`unknown` is an honest answer, a blank row is a missing one.

| Field | What it identifies |
|---|---|
| Target | package / binary / bundle id |
| Version | name + build number |
| SHA-256 | full 64-hex digest — this is what makes findings reproducible |
| Platform | Android, iOS, desktop, firmware… |
| Method | static / dynamic / both |
| Analyzed | date, or `unknown` |
| Tools | what did the cutting |
| Obtained | where the body came from |
| Analyst | who wrote it |

## The Y-incision (required sections)

`## What this is` · `## Findings` · `## Layout of this report` ·
`## Coverage` · `## Limitations` — all five, in every report.

## The full-body scan (coverage)

13 rows, one per surface an artifact can have. Each links to where it's
covered or honestly says `n/a — <why>` / `not examined`. A blank row means
the examination skipped it — which is exactly what the contract exists to
prevent. See [[Coverage checklist]].
