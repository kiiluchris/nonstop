# Hands Roadmap

Detailed prototype sequencing, semantic decisions, experiments, and learning outputs are defined in [implementation-plan.md](implementation-plan.md).

Hands remains a bounded design and prototype project until Geff reaches its first usable release.

## Phase 0 — Product and protocol semantics

### Work

- Select the initial user and workload wedge.
- Define publish acknowledgement semantics.
- Define delivery and duplicate behavior.
- Define ordering scope.
- Define reconnection and replay behavior.
- Define slow-consumer policy.
- Define protocol versioning.

### Exit criteria

- A client can predict what each acknowledgement and cursor means.
- Failure and reconnect behavior is documented.
- The first prototype has a narrow target workload.

## Phase 1 — Single-node prototype

### Work

- WebSocket server.
- Authentication interface.
- Connection lifecycle and heartbeats.
- Channel subscribe and unsubscribe.
- Publish and fan-out.
- Sequence and replay support.
- Bounded connection buffers.
- Structured logs, metrics, and traces.

### Exit criteria

- A client can connect, authenticate, subscribe, publish, disconnect, reconnect, and replay.
- Slow consumers exhibit documented bounded behavior.

## Phase 2 — Measurement

### Work

- Benchmark connection memory.
- Benchmark fan-out across channel sizes.
- Measure publish latency and throughput.
- Test reconnect storms.
- Test hot channels and slow consumers.
- Record protocol and API friction from a realistic sample application.

### Exit criteria

- Resource costs and major bottlenecks are understood.
- There is evidence supporting or rejecting the initial wedge.

## Development gate

Do not begin full multi-node development until:

- Geff has a usable release or stable maintenance rhythm.
- Hands semantics have survived prototype use.
- A real workload requires distribution.

## Phase 3 — Multi-node design

Potential work, activated only after the gate:

- Connection ownership.
- Cross-node fan-out.
- Membership and failure detection.
- Replay persistence.
- Channel placement.
- Capacity balancing.
- Hands-specific controller.

## Phase 4 — Operational distribution

Potential work:

- Self-hosted packaging.
- Cluster upgrade process.
- Security review.
- Client SDK expansion.
- Optional FauxPass integration at the management boundary.
