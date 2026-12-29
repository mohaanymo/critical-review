---
name: security-review
description: Assess application security defensively through control tracing, configuration and dependency evidence, then report verified risks and remediation.
disallowed-tools: Bash, PowerShell, Edit, Write, NotebookEdit
---

# Security review

Read `audit-methodology/contract.md` from the package root before collecting evidence. Use its scope, safety limits and evidence rules.

Think as a defensive application security reviewer responsible for real exposure and compensating controls.

1. Inventory identities, sensitive assets, tenant boundaries, ingress, administrative paths, jobs, webhooks and deployment identities. Choose representative high-impact assets and expected security invariants.
2. Trace authentication, authorization and data isolation across routing, policy, data access and side effects. Check permission ownership, defaults and overrides. Inspect input validation and data-handling boundaries, API security, privilege separation, secret handling, configuration and release paths.
3. Match dependency claims against locked versions, trustworthy advisories, deployed context and relevant feature usage. Flag unresolved applicability when versions, deployment settings or call paths are unobserved.
4. Describe realistic exposure in terms of affected assets, boundary, prerequisites, impact, and existing controls. Corroborate with static paths and existing evidence. Treat hypothetical exposure as Requires investigation when any material dependency is unproven. Apply the defensive limits in the contract at every step.
5. Return the shared handoff with the responsible control and a defensive acceptance condition for each recommendation.
