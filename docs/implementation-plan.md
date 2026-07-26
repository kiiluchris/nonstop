# Hands Implementation Plan

This document turns the Hands architecture into a bounded sequence of specifications, prototypes, and experiments. Hands is a public learning project about reliability in realtime systems, so the plan prioritizes explicit semantics and evidence over feature count.

## 1. Working product and learning thesis

The initial thesis is provisional:

> Hands is self-hostable realtime messaging infrastructure for applications that need persistent connections and predictable recovery when clients disconnect or networks are unstable.

This is narrower than a generic realtime platform. It makes connection recovery, bounded buffering, replay, duplicate handling, and operational transparency the first reliability topics.

The thesis should be validated through a single-node implementation and a realistic sample application before committing to clustering or multi-region design.

## 2. First prototype target

The first complete slice should demonstrate:

1. A client connects over WebSocket.
2. The client authenticates.
3. The client subscribes to a channel.
4. A publisher sends a message.
5. The server assigns a channel sequence.
6. The subscriber receives the message.
7. The subscriber disconnects.
8. More messages are published within the retained history window.
9. The client reconnects with a cursor and replays missed messages.
10. Slow consumers encounter a documented bounded policy rather than unbounded memory growth.

This target is sufficient to study useful reliability behavior without introducing distributed coordination.

## 3. Decisions fixed for the prototype

| Concern | Initial decision |
|---|---|
| Transport | WebSocket |
| Topology | Single server process |
| Protocol encoding | JSON during semantic prototyping |
| Channel model | Named channels within one local deployment |
| Ordering | Monotonic sequence per channel on one node |
| Publish acknowledgement | Accepted and sequenced by the server |
| Durability | Configurable short replay history; memory-backed first |
| Delivery | At-most-one live send attempt per connection, with possible replay duplicates after reconnect |
| Recovery | Client resumes from last processed channel sequence |
| Slow consumer policy | Bounded outbound buffer followed by explicit disconnect |
| Authentication | Pluggable token validation interface with a development implementation |
| Authorization | Evaluated on subscribe and publish |
| Presence | Deferred |
| Clustering | Deferred until prototype evidence requires it |
| External control plane | Optional and outside the data path |

These decisions are deliberately easy to revise before a stable protocol exists. Changes affecting client-visible semantics require an ADR and protocol-specification update.

## 4. Reliability semantics

### 4.1 Publish acknowledgement

For the first prototype, a successful acknowledgement means:

- The message passed authorization and validation.
- The server assigned a channel sequence.
- The message entered the configured local history/fan-out path.

It does **not** mean every subscriber received or processed the message.

If memory-backed history is used, the acknowledgement does not imply survival of server process loss. That limitation must be visible in the protocol and documentation.

### 4.2 Ordering

Messages are ordered only within a channel as observed through server-assigned sequence numbers on one server process.

No ordering guarantee exists across channels.

### 4.3 Disconnect and replay

A client tracks the highest sequence it has successfully processed per subscription. On reconnect, it requests messages after that cursor.

Replay can fail when:

- The cursor is older than retained history.
- The channel no longer exists under the selected lifecycle policy.
- The server restarted while using memory-only storage.

The protocol must return an explicit gap or invalid-cursor error rather than silently continue as if recovery were complete.

### 4.4 Duplicate behavior

A client may observe a message live and then receive it again during replay if the disconnect occurs around acknowledgement or cursor persistence boundaries. Clients should deduplicate by `(channel, sequence)` when duplicate processing matters.

### 4.5 Slow consumers

Each connection has a bounded outbound queue. When the queue remains full beyond the allowed policy, the server disconnects the client with an explicit reason and recovery guidance.

The first prototype should not drop arbitrary messages silently.

## 5. Initial protocol surface

Suggested client frames:

- `authenticate`
- `subscribe`
- `unsubscribe`
- `publish`
- `resume`
- `ping` / `pong`

Suggested server frames:

- `authenticated`
- `subscribed`
- `unsubscribed`
- `published`
- `message`
- `replay_complete`
- `gap`
- `error`
- `disconnect`

Every request requiring correlation should carry a client-generated request identifier. Every message delivery should carry channel, sequence, message identifier, publication time, and payload metadata.

Protocol versioning should be explicit from the first handshake even while the only version is experimental.

## 6. Component responsibilities

### `hands-protocol`

Implement first:

- Versioned frame envelope
- Client and server message types
- Validation rules
- Error codes
- Request correlation
- Serialization round-trip tests
- Protocol examples or fixtures

Keep transport-independent semantic types separate from WebSocket library details where practical.

### `hands-core`

Implement second:

- Connection and session identifiers
- Channel identifiers
- Channel sequence type
- Subscription state
- Authorization traits
- Replay cursor validation
- Slow-consumer policy types
- Channel state machine

Do not include network sockets or a distributed membership abstraction.

### `hands-storage`

Implement third:

- History append interface
- Replay-after-cursor interface
- Retention boundary reporting
- In-memory ring-buffer implementation
- Explicit gap result when history is unavailable

A durable implementation is deferred until the single-node semantics are exercised. The interface should not pretend that memory and durable storage offer identical acknowledgement guarantees.

### `hands-server`

Implement fourth:

- WebSocket listener
- Handshake and authentication
- Per-connection task lifecycle
- Channel registry
- Publish sequencing
- Fan-out
- Replay request handling
- Heartbeats and idle timeout
- Bounded outbound queues
- Graceful shutdown
- Logs, metrics, and traces

### `hands-controller`

Keep empty except for documentation during the prototype. It should not become a place to guess at clustering.

## 7. Milestone sequence

## Milestone 0 — Semantic specification

### Deliverables

- Publish acknowledgement specification.
- Ordering and duplicate-delivery specification.
- Reconnect and replay specification.
- Slow-consumer policy.
- Authentication and authorization boundaries.
- Initial protocol state machine.

### Tests or evidence

- Example timelines cover normal delivery, disconnect before processing, disconnect after processing, invalid cursor, and buffer exhaustion.
- A client author can determine how to recover without reading server code.

### Learning note

Publish an explanation of why delivery, receipt, and processing acknowledgements are different guarantees.

### Exit gate

No protocol frame is implemented until its success and failure meanings are written down.

## Milestone 1 — Protocol and connection skeleton

### Deliverables

- Versioned JSON frames.
- WebSocket handshake.
- Development authentication implementation.
- Request correlation.
- Heartbeat and idle timeout.
- Minimal command-line or example client.

### Tests

- Invalid frames return bounded errors and do not crash the server.
- Authentication timeout closes unauthenticated connections.
- Heartbeat failure closes dead connections.
- Graceful shutdown informs or closes active clients predictably.

### Learning note

Document the connection lifecycle and which failures are observable by client versus server.

### Exit gate

A client can authenticate, remain healthy through heartbeats, and receive explicit closure reasons.

## Milestone 2 — Channels and live fan-out

### Deliverables

- In-memory channel registry.
- Subscribe and unsubscribe.
- Publish authorization.
- Per-channel monotonic sequence assignment.
- Live fan-out to subscribers.
- Publish acknowledgement.

### Tests

- Sequences are monotonic per channel.
- Subscribe and publish authorization are independently enforced.
- A disconnected connection is removed from channel membership.
- Fan-out does not block the publisher on one slow socket writer.
- Cross-channel ordering is not accidentally implied.

### Learning note

Explain why the connection read path, write path, and channel coordination should be separated.

### Exit gate

Multiple clients can publish and subscribe with the documented acknowledgement and ordering semantics.

## Milestone 3 — Replay and recovery

### Deliverables

- In-memory bounded channel history.
- Cursor-based replay.
- Replay completion marker.
- Explicit invalid-cursor or history-gap response.
- Sample reconnecting client that stores its last processed cursor.

### Tests

- Replay returns messages strictly after the cursor in sequence order.
- A cursor at the latest message returns an empty successful replay.
- A cursor outside retention returns an explicit gap.
- Concurrent publication during replay has a documented handoff that avoids silent gaps.
- Duplicate delivery around reconnect is tolerated and identifiable.

### Learning note

Publish the live-to-replay handoff problem and the chosen single-node solution.

### Exit gate

The sample client can disconnect, miss messages, reconnect, and either recover fully or receive an explicit gap.

## Milestone 4 — Backpressure and bounded failure

### Deliverables

- Per-connection bounded outbound queue.
- Queue saturation metrics.
- Slow-consumer disconnect reason.
- Configurable queue and timeout limits.
- Payload and frame size limits.

### Tests and experiments

- One slow client does not block healthy clients.
- Memory use remains bounded under a non-reading client.
- Hot-channel fan-out shows predictable queue saturation behavior.
- Oversized payloads are rejected before expensive fan-out.
- Reconnecting after slow-consumer disconnection follows the replay contract.

### Learning note

Explain why disconnecting a slow client can be more reliable than silently buffering or dropping without bounds.

### Exit gate

The server remains stable under intentionally slow and non-reading clients.

## Milestone 5 — Measurement and workload validation

### Deliverables

- Benchmark harness.
- Connection memory measurement.
- Publish latency and throughput measurements.
- Fan-out tests over increasing subscriber counts.
- Reconnect-storm experiment.
- Hot-channel experiment.
- Realistic sample application, preferably one affected by unstable connectivity.

### Measurement rules

- Record hardware, runtime configuration, payload size, connection count, and retention settings.
- Publish distributions rather than only averages.
- Separate protocol correctness tests from performance benchmarks.
- Do not turn initial measurements into unsupported scale claims.

### Learning note

Publish bottlenecks and surprises, including evidence that contradicts the initial design.

### Exit gate

There is evidence that the initial product wedge is useful and a clear account of which limits come from the single-node design.

## Milestone 6 — Durable single-node history decision

This is a decision milestone, not an automatic implementation milestone.

Evaluate whether real use requires messages to survive server restart.

Possible outcomes:

1. Memory-backed history remains acceptable for the initial product.
2. Add a local durable log or database-backed history adapter.
3. Refine acknowledgement levels so clients can request stronger persistence.

The choice must follow workload evidence. Do not add durable storage merely because a realtime system might eventually need it.

## Milestone 7 — Multi-node readiness review

Do not begin clustering until all gates hold:

- Client semantics have survived realistic use.
- Single-node resource limits are measured.
- A workload cannot reasonably fit or tolerate a single-node failure boundary.
- The required availability and replay guarantees are explicit.
- Geff has reached a usable release or stable maintenance rhythm.

The review should produce a separate multi-node architecture plan covering connection ownership, channel placement, cross-node fan-out, persistence, failure detection, and replay consistency.

## 8. Critical experiment: replay handoff

The hardest early correctness boundary is moving from historical replay to live subscription without missing messages.

The prototype must choose and test a single-node strategy, such as:

1. Register the subscription under the channel lock or serialized channel task.
2. Capture the replay high-water mark.
3. Read retained messages through that mark.
4. Buffer live messages above the mark for the connection.
5. Deliver replay, then buffered live messages, then continue normally.

The exact implementation may differ, but a client must never be told replay completed while a silent sequence gap was introduced by concurrent publication.

## 9. Test strategy

Use these layers:

1. **Protocol tests:** serialization, validation, versioning, error codes.
2. **Core tests:** sequence assignment, cursor validation, subscription state, policies.
3. **Server integration tests:** real WebSocket clients, authentication, fan-out, replay, shutdown.
4. **Load and fault experiments:** slow readers, abrupt disconnects, reconnect storms, hot channels, process restarts.

Property-based tests are suitable for frame parsing and cursor/sequence boundary behavior. Network tests should use real sockets for lifecycle behavior rather than only mocked channels.

## 10. Public learning workflow

For every milestone:

- Update the protocol or delivery specification before changing observable semantics.
- Record consequential decisions as ADRs.
- Publish a development note containing the reliability question, assumptions, experiment, and result.
- Include sequence diagrams for disconnect, replay, and backpressure behavior.
- State whether a result is guaranteed, configured, measured, or merely hypothesized.
- Keep open questions explicit instead of implementing speculative distributed abstractions.

Recommended note structure:

```text
Reliability question
Client-visible guarantee
Failure scenario
Design choice
Experiment
Observed result
Trade-off
Next question
```

## 11. Deferred work

Do not include these in the initial prototype:

- Multi-node routing
- Consensus or membership protocols
- Multi-region delivery
- Presence
- Durable exactly-once delivery
- Per-message processing acknowledgements
- Large SDK matrix
- Complex tenant billing
- FauxPass-specific APIs
- Generic controller framework
- Binary protocol optimization before semantics stabilize

## 12. First issue set

1. Write publish acknowledgement and delivery-semantics table.
2. Specify connection state machine.
3. Specify channel cursor and gap behavior.
4. Define versioned protocol envelope and error codes.
5. Implement protocol serialization fixtures.
6. Implement WebSocket handshake and authentication timeout.
7. Implement heartbeat and idle detection.
8. Implement channel registry and subscription lifecycle.
9. Implement per-channel sequence allocation.
10. Implement publish acknowledgement and live fan-out.
11. Implement bounded in-memory channel history.
12. Implement replay-after-cursor.
13. Test concurrent publish during replay handoff.
14. Implement bounded outbound queues and slow-consumer closure.
15. Build reconnecting example client.
16. Add connection-memory and fan-out benchmark harness.

The first stable output should be a semantic prototype, not a distributed platform.
