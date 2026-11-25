# Roadmap

| Piece | State |
|---|---|
| Identities, encrypted and signed envelopes | ✅ 1.0 |
| Replay protection across restarts | ✅ 1.0 |
| Keys in the OS key store | ✅ 1.0 |
| mDNS discovery | ✅ 1.0 |
| Size and nesting limits, fuzzing, e2e attacker test | ✅ 1.0 |
| QR code pairing | ✅ 1.1 |
| 6-digit code pairing with a PAKE (CPace) | 🧪 1.5.0rc1, experimental |
| TCP transport for large messages (up to 1 MiB) | ✅ 1.2 |
| `Host` / `Device` high-level API (transport, discovery, pairing in one) | ✅ 1.1 |
| Forward secrecy (session keys, replaced every 10 minutes) | ✅ 1.3 |
| Signed build provenance on releases | ✅ 1.3 |
| Reliable delivery, request/reply, broadcast, asyncio, optional pairing codes | ✅ 1.4 |
| `lanpair` command (`host`, `join`, `send`, `devices`, `forget`) | ✅ 1.5.0rc1 |
| Merged branches deleted by the bot, `/keep-branch` to keep one | ✅ (project bot) |
| External security review, especially of the 6-digit code pairing | wanted |

Ideas and help are welcome in [issues](https://github.com/TonyD365/lanpair/issues) and
[discussions](https://github.com/TonyD365/lanpair/discussions).
