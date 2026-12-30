# Roadmap

The versions are learning milestones, not deadlines or release promises.

| Version | Goal | Exit criteria |
| --- | --- | --- |
| v0 | Browser chat prototype, not encrypted | Two browsers join a room by link and exchange live messages and photos; disconnects, a third joiner and oversized or invalid photos are handled and tested. |
| v1 | End-to-end encryption in the browser | Two browsers exchange authenticated ciphertext for messages and photos using an evaluated established protocol implementation; wrong-key and tampering tests fail safely. |
| v2 | Accounts and reliable messaging | Sign-in, offline queue, acknowledgments, retries, deduplication, reconnect and retention tests. |
| v3 | Encrypted local history | Device key storage and identity-change handling. |
| v4 | Mobile apps | Secure storage, notifications without plaintext and device lifecycle. |
| Later | Hardening and possible beta | Independent security review, privacy controls, abuse prevention and operational readiness. |

## v0 build sequence

1. FastAPI WebSocket relay: create and join a two-person room, forward messages, handle disconnects.
2. React and TypeScript page: name, room link, live messages, online and typing status, "test only, not encrypted" label.
3. Photos: pick or drag in, preview, then "Wire it".
4. Tests for room limits, disconnects and photo type and size checks.

No accounts, database or message history in v0. Do not deploy v0 or use real private messages.

## Before v1

1. Isolated authenticated-encryption and key-exchange demonstrations.
2. Identity authentication and key-substitution threat demonstration.
3. Evaluate established messaging protocols and libraries for security properties, browser support and licensing.

The TCP echo experiment is optional background and no longer blocks the prototype.
