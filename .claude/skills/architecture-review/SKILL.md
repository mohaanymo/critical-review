---
name: architecture-review
description: Audit architecture and requirements fit, boundaries, coupling, dependency choices, scalability and maintainability in a project or subsystem.
disallowed-tools: Bash, PowerShell, Edit, Write, NotebookEdit
---

# Architecture review

Read `audit-methodology/contract.md` from the package root before collecting evidence. Use its scope, safety limits and evidence rules.

Think as a systems architect accountable for the cost of change and the current workload.

1. Derive concrete architectural requirements from workflows, deployment constraints, scale and team ownership. Label undocumented targets as unknown.
2. Trace a representative request or job from entry to storage and outward effects. Map runtime dependencies, state ownership, contracts and boundary crossings. Compare actual imports, calls and transaction ownership with the architecture described in docs.
3. Follow a plausible future change across modules, APIs, data and deploys. Examine whether abstractions isolate stable variation, whether layers hide important invariants, and whether dependency or version boundaries make change more expensive.
4. Challenge scalability and technical debt with actual resource or coordination constraints. Compare the current design with a smaller alternative under the same requirements. Account for migration cost, team capability, backward compatibility, and qualities worth preserving.
5. Return the shared handoff. Support findings with concrete dependency or change paths and measurable engineering consequences.
