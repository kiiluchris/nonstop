# Delivery Semantics — Draft

This document records decisions that must be finalized before the prototype API stabilizes.

## Publish acknowledgement

Choose and document one meaning for the first protocol version:

- accepted by server memory;
- assigned a channel sequence;
- persisted for replay; or
- another explicit durability point.

Acknowledgement must not imply delivery to every subscriber unless the protocol can actually prove that condition.

## Ordering

Define the supported ordering scope. Per-channel sequencing is the leading initial option, but it must be evaluated against implementation and storage cost.

## Replay

A replay cursor should identify a stable point in a channel history. Define:

- cursor lifetime;
- retention window;
- missing-history response;
- duplicate behavior around reconnect;
- authorization checks during replay.

## Backpressure

Every connection has bounded queues. When limits are reached, Hands must apply a documented policy such as dropping a class of messages, rejecting publishes, or disconnecting the slow consumer.

## Open questions

- Presence semantics.
- Whether transient and durable channels are distinct.
- Message history storage for the first prototype.
- Maximum payload size.
