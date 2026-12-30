# Wireo

Wire a message or a photo to one other person. Formerly SilentWired.

A privacy-first, one-to-one messaging project exploring end-to-end encryption, networking, and distributed systems.

**Status: experimental; not suitable for sensitive or real-world private communication.** No messaging or cryptographic implementation exists yet.

## Mission

From v1, only the intended, verified endpoints should be able to decrypt private messages. The server should transport ciphertext and never hold users' private messaging keys or plaintext conversations. No master decryption key or plaintext fallback.

## Development

Development happens on the [`v0` branch](../../tree/v0), which has the roadmap and architecture. v0 is a browser chat prototype for test data only and is not end-to-end encrypted. Encryption comes in v1.

Production cryptography must use established, reviewed protocols and implementations. A public launch is optional and depends on security review, reliability, privacy and operational readiness. No security guarantees are claimed at this stage.

License and production technology choices are pending.
