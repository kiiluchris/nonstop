# Hands

> Realtime messaging infrastructure with explicit delivery and recovery semantics.

**Status:** Design and experimental prototyping.

Hands is a standalone realtime messaging system for persistent client connections, channels, fan-out, reconnection, and replay. The first implementation focuses on a single-node server so that client semantics and resource behavior can be validated before distribution is introduced.

## Initial goals

- WebSocket connection lifecycle management.
- Authenticated publish and subscribe.
- Channels and subscriptions.
- Explicit message sequencing and replay cursors.
- Reconnection and session recovery.
- Backpressure and connection limits.
- Message history suitable for short-term replay.
- Strong operational visibility.

## Current development scope

Hands is not yet the primary implementation project. Initial work is limited to:

1. Defining delivery, ordering, and replay semantics.
2. Defining the client-facing protocol.
3. Building a single-node prototype.
4. Measuring memory, connection, and fan-out behavior.
5. Reassessing after Geff reaches its first usable release.

## Non-goals for the first prototype

- Global multi-region routing.
- A complete managed service.
- Presence at internet scale.
- A generic event-streaming platform.
- A dependency on Geff or FauxPass.
- Premature cluster and shard abstractions.

## Architecture at a glance

```text
Clients
   |
WebSocket / protocol layer
   |
Connection + channel core
   |
Sequencing, fan-out, replay, backpressure
   |
Local storage adapter
```

The initial server is single-node. Multi-node architecture follows only after protocol and delivery semantics are stable.

## Relationship to Geff

Hands is independently deployable and does not require Geff. Geff may later execute asynchronous supporting work such as webhook delivery, delayed cleanup, reconciliation, or usage aggregation. It must not sit in the realtime message hot path.

## External management boundary

Hands is independently deployable and must not require a hosted control plane. A generic external manager may eventually manage clusters, regions, configuration, versions, and tenant deployments. It must not route messages, maintain live subscriptions, or own active connection state.

FauxPass is the planned managed offering and may become one consumer of these public management interfaces.

## Repository layout

```text
crates/
  hands-core/        Connection, channel, and delivery domain rules
  hands-protocol/    Client protocol and versioning
  hands-server/      Network server and runtime
  hands-storage/     Replay and persistence interfaces
  hands-controller/  Future Hands-specific cluster management
docs/
  architecture.md
  roadmap.md
  specifications/
  adr/
examples/
```

See [docs/implementation-plan.md](docs/implementation-plan.md), [docs/roadmap.md](docs/roadmap.md), and [docs/architecture.md](docs/architecture.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
