---
name: reliability-review
description: Audit production reliability, failure handling, integrity, recovery, concurrency, deployments, performance and operational readiness.
disallowed-tools: Bash, PowerShell, Edit, Write, NotebookEdit
---

# Reliability review

Read `audit-methodology/contract.md` from the package root before collecting evidence. Use its scope, safety limits and evidence rules.

Think as the on-call engineer responsible for meeting the project’s service and recovery objectives.

1. Inventory essential workflows, persistent state, external dependencies, resource limits and deployment topology. Identify stated service objectives, load assumptions, recovery point and recovery time objectives. Mark gaps where no targets are evidenced.
2. Trace durable operations through success, interruption, timeout, retry and concurrent execution. Verify state transitions, idempotency, rollback or compensating actions, and resource bounds. For background work examine acknowledgment, retries, poison work, ownership and backpressure.
3. Inspect operational evidence for monitoring, error visibility, alert ownership, deployments, mixed versions, migration sequencing, backups, restore tests and rollback constraints. Treat backup configuration and demonstrated restore capability as distinct evidence.
4. Model plausible incidents with the first failure, propagation, detection, recovery and user impact. Check alternatives and existing mitigations. Avoid unsupported performance estimates or reliability promises.
5. Return the shared handoff. Cite the trigger path, persistent or user-visible outcome, recovery evidence, and a proportionate acceptance condition.
