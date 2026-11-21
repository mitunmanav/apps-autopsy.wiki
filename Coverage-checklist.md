# Coverage checklist

The 13 surfaces every teardown must account for. Missing coverage must be
marked `n/a — <reason>` or `not examined`, never left blank.

1. **Identity & signing** — package/binary, version, signer certs, source stamps
2. **Components & exported surface** — activities/services/providers, IPC, deep links
3. **Permissions** — declared, dangerous, signature-level
4. **Network & API surface** — hosts, endpoints, auth headers, pinning
5. **SDKs, ads & trackers** — analytics, attribution, ad networks, crash reporting
6. **Native code & JNI** — `.so`/`.dll` inventory, exports, hardening
7. **Persistence & local data** — databases, preferences, caches, files
8. **Protection & obfuscation** — R8, packers, integrity VMs (pairip), anti-tamper
9. **Embedded config & shipped secrets** — keys, license strings, remote config
10. **Monetization** — billing, ads, premium gates, subscriptions
11. **Feature inventory** — every user-facing feature mapped
12. **Updates & dynamic delivery** — OTA, splits, dynamic features, remote config
13. **Privacy** — data collection, consent flows, private modes
