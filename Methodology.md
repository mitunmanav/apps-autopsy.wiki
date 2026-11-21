# Methodology

How the reports in this repo were produced.

## Toolchain

`tools/setup.sh` installs the basics (apktool, JADX). The existing reports
were produced primarily with **REA** (an MCP reverse-engineering server
wrapping JADX-headless 0.7.1, apktool, IL2CPP metadata analysis, ELF
inspection) plus local runs of JADX 1.5.6, apktool, aapt2, baksmali,
`unzip`, `keytool`, `strings` and `sha256sum`.

## Rules

- **Static analysis by default.** The artifact is never executed. Anything
  not statically provable is tagged `unk` — runtime claims require a
  dynamic-analysis pass documented as such.
- **Identity first.** Record package/binary, version, and the full SHA-256
  before anything else. Every claim must trace back to that artifact.
- **Claim tags.** `obs` observed in the artifact · `inf` inferred from
  evidence · `unk` unknown. Names alone are not behavior evidence.
- **Evidence.** Keep evidence records/bundles with the report when your
  tooling emits them — they are what makes claims checkable.
- **Coverage.** Work the [[Coverage checklist]]: every row linked or
  honestly marked `n/a` / `not examined`.
- **No binaries, no decompiled source, no secrets** in the repo. Reports
  and evidence only.
