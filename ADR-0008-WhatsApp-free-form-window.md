# ADR-0008: WhatsApp free-form-only replies in v1

Status: **Accepted — implementation pending**

Decision date: 8 September 2026. Decision owner: repository maintainer.

## Context

WhatsApp restricts free-form business replies to its customer-service window.

## Decision

Track provider message occurrence, edge receipt and processing time separately. Use the latest genuine provider inbound timestamp monotonically for the 24-hour window. Enforce at UI, API and dispatch/retry. Outside the window block free-form text/attachments, preserve drafts and explain that the customer must message again. Defer approved-template sending.

## Alternatives

Considered approved-template selection in v1. Deferral bounds scope; a template system does not inherently require every suggested sync feature. UI-only checks and receipt/processing-based window extensions are rejected.

## Consequences

Delayed queues reduce remaining reply time. No automatic email fallback without verified identity and explicit supported channel choice. Customer names or phone numbers do not grant portal access. The messaging rule is not a claim that all service messages are free.

## Implementation and validation

Acceptance tests and implementation tracking: [#55](https://github.com/nathcymru/Tocyn/issues/55), [#51](https://github.com/nathcymru/Tocyn/issues/51). No production execution is authorised by this ADR.

## Primary references

Checked 8 September 2026; recheck limits/API versions during implementation.

- [meta](https://whatsappbusiness.com/policy/)
- [metaapi](https://www.postman.com/meta/whatsapp-business-platform/documentation/wlk6lh4/whatsapp-cloud-api)

[ADR index](Architecture-decision-records)
