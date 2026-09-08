# ADR-0005: Encrypted credentials and bounded ingress caching

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Global ingress needs fast verification while revocation and tenant routing remain authoritative.

## Decision

Use indexed tenant/connection records, authenticated encryption bound to credential purpose/tenant/connection, and versioned rotation. Keys stay in Worker secrets. Bounded isolate memory expires no later than 30 seconds from authoritative-read start; no stale extension or KV refresh that resets freshness. Consumer writes conditionally check current status/version and dispatch rechecks authority.

## Alternatives

Considered authority reads on every ingress and optimistic indefinitely refreshed caches. Choose bounded ingress caching with authoritative downstream protection; cache misses still fetch authority.

## Consequences

Warm caches are not guaranteed under sparse traffic or isolate churn. Revoked credentials may pass ingress briefly but cannot authorise a later guarded write. Already-issued external requests cannot be recalled. No guarantee of exact globally instantaneous revocation or sub-50ms cold reads.

## Implementation and validation

Acceptance tests and implementation tracking: [#51](https://github.com/nathcymru/Tocyn/issues/51), [#50](https://github.com/nathcymru/Tocyn/issues/50). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)
- [dolife](https://developers.cloudflare.com/durable-objects/concepts/durable-object-lifecycle/)

[ADR index](Architecture-decision-records)
