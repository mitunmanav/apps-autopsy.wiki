# Coverage checklist

The 13-point examination. A complete teardown accounts for every row —
a link to where it's covered, or an honest `n/a — <reason>` /
`not examined`. Never blank.

| # | Surface | What you're looking for |
|---|---|---|
| 1 | Identity & signing | package/binary, version, signer certs, source stamps — which build is this, really? |
| 2 | Components & exported surface | activities, services, providers, IPC, deep links — the doors and windows |
| 3 | Permissions | declared, dangerous, signature-level — what it's allowed to touch |
| 4 | Network & API surface | hosts, endpoints, auth headers, pinning — who it talks to |
| 5 | SDKs, ads & trackers | analytics, attribution, ad networks, crash reporters — the passengers |
| 6 | Native code & JNI | `.so`/`.dll` inventory, exports, hardening — the parts you can't read in Java |
| 7 | Persistence & local data | databases, prefs, caches — what it remembers |
| 8 | Protection & obfuscation | R8, packers, integrity VMs (pairip), anti-tamper — what it hides behind |
| 9 | Embedded config & shipped secrets | API keys, license strings, remote config — what it carries in its pockets |
| 10 | Monetization | billing, ads, premium gates — how it makes money |
| 11 | Feature inventory | every user-facing feature, mapped |
| 12 | Updates & dynamic delivery | OTA, splits, dynamic modules, remote config — what can change post-install |
| 13 | Privacy | data collection, consent flows, private modes — what it knows about you |

`n/a` is a finding too — "no monetization surface found" tells the reader
something a missing row doesn't.
