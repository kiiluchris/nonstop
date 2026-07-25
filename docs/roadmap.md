# Roadmap

Hands is pre-alpha. The immediate objective is to learn from a working realtime
messaging system before committing to a broad platform architecture.

## Phase 0 — Define the contract

- Define the initial publish/subscribe model.
- Define channel semantics.
- Define the first client protocol.
- Specify initial delivery and ordering guarantees.
- Decide what successful publish acknowledges.
- Establish implementation and module boundaries.

## Phase 1 — Single-node messaging

Build the smallest end-to-end realtime system.

- Accept client connections.
- Allow clients to subscribe to channels.
- Accept published messages.
- Route messages to connected subscribers.
- Handle disconnects and slow consumers safely.
- Add protocol and load tests.

Success means multiple clients can connect, subscribe, publish, and receive messages
through one Hands node with clearly documented semantics.

## Phase 2 — Operability

- Add structured observability.
- Expose connection and message-flow metrics.
- Add graceful shutdown and connection draining.
- Establish resource limits and backpressure behavior.
- Benchmark latency, throughput, and memory use.

## Phase 3 — Multi-node routing

- Define node membership and routing strategy.
- Route publications to subscribers connected to other nodes.
- Define behavior during node failure and topology changes.
- Test partitions, reconnects, and rolling deployments.

## Phase 4 — Durable capabilities

Add durability only where the product semantics require it.

- Identify operations that require reliable background execution.
- Use Geff or another reliable-execution implementation rather than coupling that
  machinery to the realtime data plane.
- Introduce message history/replay using existing storage if product requirements
  demand it.
- Define retention and replay semantics explicitly.
- Keep reliable execution and durable history conceptually separate.

## Phase 5 — Platform capabilities

Driven by actual usage, consider:

- authentication and authorization policies
- presence
- message history and replay
- stronger delivery modes
- webhooks
- SDKs
- administrative APIs and tooling
- tenant quotas and rate limiting

Each capability should come with an explicit operational and delivery model rather than
being added solely for feature parity with existing messaging platforms.

## Primitive discovery

Hands can expose infrastructure problems that are useful beyond realtime messaging,
including reliable execution, durable logs, distributed membership, ephemeral state,
and distributed rate limiting.

These should be treated as discovery opportunities, not an instruction to create more
projects. Extraction should happen only when multiple independent use cases and real
workload requirements justify it.
