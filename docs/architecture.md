# Hands Architecture

## 1. Purpose

Hands provides realtime messaging infrastructure for persistent client connections. Its architecture separates the latency-sensitive data plane from slower product and deployment management concerns.

## 2. Design principles

1. **Define semantics before distribution.** Delivery, ordering, replay, and reconnection behavior must be explicit on one node before clustering.
2. **Protect the data path.** Realtime delivery must not synchronously depend on Geff, FauxPass, billing, or external control services.
3. **Apply backpressure deliberately.** Slow consumers and hot channels must have observable, bounded behavior.
4. **Remain independently deployable.** A developer should be able to run Hands without the wider product suite.
5. **Measure before abstracting.** Connection memory, fan-out costs, and replay behavior should drive later architecture.

## 3. Initial components

### hands-protocol

- Message envelopes
- Authentication handshake
- Subscribe and unsubscribe
- Publish acknowledgements
- Sequence and replay cursors
- Error representation
- Heartbeat and reconnection metadata
- Protocol versioning

### hands-core

- Connection identity and state
- Channel and subscription state
- Delivery sequencing
- Backpressure policy
- Session recovery rules
- Authorization interfaces

### hands-server

- WebSocket listener
- Connection runtime
- Protocol dispatch
- Channel fan-out
- Heartbeats and idle detection
- Graceful shutdown
- Metrics and traces

### hands-storage

Initial interfaces for:

- Short-term message history
- Cursor-based replay
- Session recovery metadata

The prototype may begin with memory-backed storage and add a durable adapter only when required by the selected semantics.

### hands-controller

Reserved for Hands-specific multi-node management. It should remain minimal or empty during the single-node phase.

Future responsibilities may include:

- Node membership
- Connection and channel placement
- Cluster health
- Routing configuration
- Capacity balancing

These are product-specific responsibilities and should not be moved wholesale into FauxPass.

## 4. Delivery semantics to define

Before implementation stabilizes, specify:

- Whether publish acknowledgement means accepted, sequenced, persisted, or delivered.
- Ordering scope: connection, channel, publisher, or none.
- Replay retention and cursor validity.
- Duplicate delivery behavior after reconnect.
- Slow-consumer handling.
- Maximum message and buffer sizes.
- Authorization evaluation points.

## 5. Single-node first

The first prototype includes:

- Authenticated WebSocket sessions
- Channels
- Publish and subscribe
- Per-channel sequencing, if selected
- Replay cursor support
- Heartbeats
- Reconnection metadata
- Bounded buffers and explicit disconnect policy

No distributed consensus or cross-node routing should be introduced in this phase.

## 6. Multi-node direction

Later distribution may require:

- Connection ownership
- Cross-node fan-out
- Channel membership indexes
- Message persistence
- Subscription reconstruction
- Node failure detection
- Hot-channel mitigation
- Regional routing

The exact design must follow measured workload and validated product requirements.

## 7. Geff boundary

Geff may later execute durable asynchronous work around Hands:

- Webhooks
- Audit processing
- Usage aggregation
- Delayed cleanup
- Reconciliation

Geff must not process heartbeats, route every message, maintain live subscriptions, or determine immediate connection ownership.

## 8. External management boundary

Hands has no data-plane dependency on an external control plane. FauxPass may eventually be one consumer of generic management interfaces. An external manager may manage:

- Organizations, projects, and environments
- Hands deployment intent
- Region selection
- Versions and configuration rollout
- Cluster inventory
- Usage metering

Hands retains ownership of connection, channel, routing, replay, and cluster-specific semantics. No external control-plane dependency is required now.

## Workspace naming

Workspace directories use concise local names such as `crates/core` and `crates/server`. Cargo package names remain project-prefixed, such as `hands-core` and `hands-server`, so published crates and dependency graphs remain unambiguous. The server package exposes the `hands` executable.
