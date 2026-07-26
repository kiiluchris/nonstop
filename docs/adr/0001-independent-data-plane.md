# ADR 0001: Keep the Hands data plane independent

- Status: Accepted
- Date: 2026-07-26

## Context

Hands may coexist with Geff and eventually be managed through FauxPass. Realtime message delivery is latency-sensitive and must tolerate failures in supporting systems.

## Decision

The Hands data plane will not require Geff or FauxPass. Integrations with those systems will be asynchronous or management-plane concerns.

## Consequences

- Active connections and message delivery survive control-plane unavailability.
- Hands must own its connection and routing semantics.
- Geff is suitable only for durable supporting workflows.
- FauxPass integration is deferred until deployments create proven shared needs.
