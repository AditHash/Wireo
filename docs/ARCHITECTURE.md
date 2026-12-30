# Architecture — proposed

## v0 browser prototype

```mermaid
flowchart LR
  A["Browser A"] <-->|"WebSocket: messages, photos"| R["FastAPI relay: rooms in memory"]
  R <-->|"WebSocket: messages, photos"| B["Browser B"]
```

- Client: React and TypeScript. Server: FastAPI with WebSockets.
- A room holds at most two people and is joined through an unguessable link.
- The relay forwards messages and photos without writing them to disk, a database or logs. A room and its contents end when both people leave.
- Photos: JPEG, PNG and WebP, up to about 5 MB each. The server enforces type and size.
- The relay sees plaintext, so the page shows a "test only, not encrypted" label.

## Target design from v1

```mermaid
flowchart LR
  A["Alice client: keys + encryption"] <-->|"Ciphertext over TLS"| R["Relay: auth, routing, queue"]
  R <-->|"Ciphertext over TLS"| B["Bob client: keys + decryption"]
  R --- D["Public keys + temporary ciphertext"]
```

## Boundaries

- Clients generate and protect private keys locally, establish authenticated sessions, encrypt outgoing messages and verify/decrypt incoming messages.
- Relay authenticates accounts/devices, publishes public key material, routes opaque envelopes and eventually queues messages for offline recipients.
- Durable storage, when introduced, holds only required account/routing data, public keys and encrypted envelopes. Local history belongs on clients with secure storage.
- TLS remains required even with end-to-end encryption.

## Proposed delivery semantics

Persist encrypted envelopes before acknowledging acceptance; use stable message IDs for retries; recipients acknowledge durable local acceptance; delete queued envelopes after delivery according to a retention policy. No exactly-once transport guarantee is assumed.

## Open decisions

Protocol/library and license, identity verification UX, key transparency, device enrollment/recovery, metadata retention, storage and language choices. Evaluate before implementing production paths. Multi-device support is deferred.
