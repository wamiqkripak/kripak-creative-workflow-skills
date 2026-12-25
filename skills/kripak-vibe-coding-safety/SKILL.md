---
name: kripak-vibe-coding-safety
description: Establish proportionate security, authorization, preservation and release gates for AI-assisted web applications and SaaS projects.
---

# Secure, save, and ship

## Inputs

Identify project class, stakeholders, data and payment scope, trust boundaries, dependencies, deployment arrangements and recovery requirements. Distinguish public brochure sites from authenticated applications and data- or payment-sensitive products.

## Workflow

1. Map actors, assets, trust boundaries and likely failure modes. Use the least complex suitable architecture. Minimize collected information and external dependencies.
2. Keep credentials in appropriate server-side or deployment secret storage. Do not put secrets, personal records or private configuration into client assets, repository history, logs or shared examples. Use scoped credentials and environment separation.
3. Enforce the application's authorization server-side by resource and action. Check untrusted input, output rendering, query parameterization, session/cookie protections, CSRF where relevant, and bounded request/resource handling. Inspect dependency provenance before adding or running code.
4. For sensitive workflows, ensure trusted server-side pricing and state, provider-authenticated webhooks and durable idempotency where relevant. Do not assume a client request or visibility flag proves authorization. Do not perform real payments as a test.
5. Use synthetic fixtures and authorized private test environments to verify normal, denied, cross-account, invalid-input, replay and failure cases as applicable. Assess and repair the actual project; do not probe unauthorized third-party services.
6. Preserve versioned source, dependency lockfiles, documented migrations and asset rights. Keep credentials separately. Use appropriate independent backups and test an isolated restoration, accounting for data ownership and avoiding duplicate real-world effects.
7. Produce a release record: commit identifier, check results, risk decisions, unresolved blockers, rollback/recovery procedures and authorized go-live decision. Public exposure and destructive or financially consequential changes require the appropriate approval.

## Deliver

A scope-specific threat model and test matrix, preservation and recovery checklist, and a plain-language release assessment. These are preparation and engineering review practices, not a certification of security or a substitute for qualified specialist review.

Primary references: [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/), [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/), [MDN HTTP security guidance](https://developer.mozilla.org/en-US/docs/Web/Security).
