# Wireo

Wire a message or a photo to one other person. Privacy-first, one-to-one messaging. A personal engineering project exploring secure communication, networking, cryptography and distributed systems.

**Status: v0 — browser prototype planned, not implemented yet. v0 is not end-to-end encrypted: the server can read messages and photos. Test data only.**

Formerly SilentWired.

## Goal

From v1, only verified intended endpoints should be able to decrypt messages. The relay handles ciphertext and necessary routing metadata, never plaintext or private messaging keys. No master key or plaintext fallback.

## Start here

- [Vision](docs/VISION.md)
- [Roadmap](docs/ROADMAP.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Threat model](docs/THREAT_MODEL.md)
- [Learning experiments](experiments/README.md)
- [Security policy](SECURITY.md)

## Development

Build small, understand the mechanics, test normal and failure cases, and document trade-offs before adding components. The v0 branch is the initial working branch. Production cryptographic implementation and licensing remain undecided.
