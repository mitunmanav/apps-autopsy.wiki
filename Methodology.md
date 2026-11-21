# Methodology

How the bodies get opened.

## The golden rule

**Don't run the patient.** Default is static analysis — the artifact is
never executed. What can't be proven statically gets tagged `unk`, not
guessed. Runtime claims need a documented dynamic pass.

## Tools of the trade

`tools/setup.sh` installs the basics (apktool, JADX). The existing reports
were produced mostly with **REA** (an MCP reverse-engineering server over
JADX-headless 0.7.1, apktool, IL2CPP metadata, ELF inspection) plus local
JADX 1.5.6, apktool, aapt2, baksmali, `unzip`, `keytool`, `strings`,
`sha256sum`.

## Procedure

1. **Toe tag first.** Package/binary, version, full SHA-256 — before
   anything else. Every claim must trace to that artifact.
2. **Tag every claim.** `obs` observed · `inf` inferred · `unk` unknown.
   A class name alone is not proof of behavior.
3. **Work the checklist.** All 13 [[Coverage checklist|coverage rows]] —
   linked or honestly marked.
4. **Keep the evidence.** If your tools emit evidence bundles, commit them.
   They're what lets a second analyst check your work.
5. **Nothing goes in the bag.** No binaries, no decompiled source, no
   secrets in the repo — reports and evidence notes only.

## Second opinion

A report becomes **Verified** when another analyst reproduces its findings
from the same hash. Nothing is verified yet — the morgue is waiting.
