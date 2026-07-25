# Architecture

## Goal

Hands is an independent realtime messaging platform for moving events between
publishers and connected subscribers.

The initial architecture should remain deliberately small while the protocol,
performance characteristics, and delivery guarantees are validated.

## Responsibilities

Hands is expected to grow around concerns such as:

- client connections
- authentication and authorization
- channels
- publishing
- subscriptions
- message routing and fan-out
- connection and presence state
- horizontal scaling
- message history and replay where required
- delivery guarantees where appropriate

Not all of these belong in the first implementation.

## High-level model

```text
Publisher
    |
    v
Hands messaging core
    |
    +----> connected subscribers
    |
    +----> optional durable/history path
    |
    +----> durability-sensitive background work
```

The realtime data plane belongs to Hands. It should remain specialized for low-latency,
high-throughput delivery rather than routing every message through a generic durable
execution mechanism.

## Reliable execution

A mature messaging platform will likely need reliable execution for work surrounding
the realtime data plane: retries, cleanup, webhook delivery, reconciliation, delayed
operations, provisioning, or other work that must survive process failure.

Hands needs this capability whether it is provided by Geff or another implementation.

Geff is a natural candidate because it is an independent runtime for this class of
problem. Hands must not, however, depend on Geff as part of its public product identity
or push messaging-specific semantics into Geff.

## Durable history and replay

If Hands provides retained messages or replay, it needs a durable ordered history:

```text
append -> persist -> order -> retain -> replay
```

This is a different primitive from reliable execution.

Hands should initially use existing storage infrastructure rather than prematurely
building a specialized log or storage engine. If real workloads eventually demonstrate
requirements that existing infrastructure cannot satisfy, the durable-log subsystem
may deserve separate architectural treatment.

## Distributed routing and membership

With multiple nodes, Hands must locate subscribers and route publications across the
cluster.

This introduces concerns such as:

- node membership
- failure detection
- connection ownership
- channel or partition ownership
- topology changes
- routing and rebalancing

These are reusable distributed-systems primitives, but should remain internal to Hands
unless independent use cases and differentiated requirements justify extraction.

## Ephemeral distributed state

Presence and connection metadata are rapidly changing and often ephemeral. Their
semantics differ from durable message history.

Hands will eventually need clear rules for heartbeats, expiry, disconnects, reconnects,
node failure, and state propagation.

## Product boundaries

When Hands needs a new subsystem, ask:

1. Is this fundamentally realtime messaging?
2. Is Hands rebuilding a general infrastructure capability?
3. Do independent systems need the same semantics?
4. Is existing infrastructure already sufficient?

A capability should become a separate primitive or product only when real requirements
demonstrate that the abstraction is independently useful.

## Initial data plane

The first useful system should establish a simple path:

```text
Publisher -> Hands -> Channel -> Connected Subscriber
```

The design should answer a few questions before accumulating features:

- What does successful publish mean?
- When can messages be lost?
- What ordering, if any, is guaranteed?
- How are slow consumers handled?
- How does routing work across multiple nodes?
- Which state is ephemeral and which state must be durable?

These guarantees should be explicit rather than implied by implementation details.

## Design principles

1. Keep the realtime path lightweight.
2. Make delivery semantics explicit.
3. Separate ephemeral connection state from durable state.
4. Keep reliable background execution separate from realtime transport.
5. Design for horizontal distribution without requiring it on day one.
6. Prefer existing infrastructure until workloads justify specialized primitives.
7. Extract reusable infrastructure only after independent use cases validate it.
8. Keep Hands viable as a standalone product regardless of its internal dependencies.
