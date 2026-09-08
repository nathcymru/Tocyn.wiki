# ADR-0002: Owner ceilings, delegated budgets and strict admission

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

Tenants need autonomy without consuming another tenant's allocation. A cached exhausted flag alone cannot enforce a strict ceiling.

## Decision

Owner sets account and tenant ceilings; tenant admins may only lower them. Reserve 20% of owner-declared capacity by default for recovery/security/alerts. Warm ingress consumes preallocated bounded credits; on a miss replenish authoritatively or reject visibly. No optimistic unbudgeted enqueue or automatic paid contingency. Audit changes and distinguish estimates, measured usage and outstanding reservations.

## Alternatives

Rejected: tenant-controlled global ceilings, owner-only day-to-day controls, optimistic acceptance based solely on stale flags, and conditional automatic overage billing.

## Consequences

Cold quota paths can exceed the warm latency target. Lost grants must not be reissued unsafely. Refusal occurs before success acknowledgement; finite provider retries can mean undelivered requests. Deduplicated external alerts need reserved capacity and may still fail; dashboard state is not independent out-of-band notification.

## Implementation and validation

Acceptance tests and implementation tracking: [#50](https://github.com/nathcymru/Tocyn/issues/50), [#51](https://github.com/nathcymru/Tocyn/issues/51), [#52](https://github.com/nathcymru/Tocyn/issues/52). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [queues](https://developers.cloudflare.com/queues/platform/pricing/)
- [slack](https://docs.slack.dev/apis/events-api/)
- [d1](https://developers.cloudflare.com/d1/platform/pricing/)

[ADR index](Architecture-decision-records)
