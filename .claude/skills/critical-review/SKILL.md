---
name: critical-review
description: Run a read-only project audit across architecture, security, reliability, product and business, and frontend when present. Use for project viability or production readiness assessments.
disallowed-tools: Bash, PowerShell, Edit, Write, NotebookEdit
---

# Critical project audit

Read `audit-methodology/contract.md` and `audit-methodology/report.md` from the root where this package is installed. If the audit target differs from the package root, keep the two roots explicit in every handoff.

## 1. Discovery

Resolve the target, intended decision and evidence snapshot. Inventory source and workspace manifests, entry points, requirements, product material, lockfiles, tests, data models, integrations, deployment and operational artifacts. Read the actual paths behind one representative user journey and one critical state or data flow. Compare documented intent with observed implementation. Identify critical actors, data and trust boundaries, runtime dependencies, and environments. Record requirements, business objectives, supported workloads, and unknowns with provenance. If context is missing, proceed with bounded assumptions and ask targeted questions when the answer can change scope or block the verdict.

Detect any user-facing frontend, including admin UI, web, desktop, or mobile. Locate route or screen entry points and existing screenshots, design artifacts, or a user-authorized running interface. Include frontend review automatically whenever such a frontend exists. Record the evidence for skipping it on projects without an interface. Look for rendered evidence before delegation. If the frontend agent lacks a browser tool, collect neutral rendered captures through an approved read-only browser or request existing captures, and supply paths or inspectable image inputs with route, viewport, state, and build provenance. Do not start the application or interact with mutating flows to obtain coverage.

## 2. Independent investigation

Dispatch these roles with one neutral brief per reviewer. Start as many independent roles concurrently as the tool and client limits permit and queue the rest. Give them the target and package roots, snapshot, purpose, requirements and their sources, paths to start from, access and exclusions, and required handoff format. Give the frontend reviewer the available rendered surfaces and access limitations. Avoid feeding suspected defects, severities, conclusions, or peer findings into initial investigation. Collect all handoffs before cross-examination.

| Role | Skill |
| --- | --- |
| `architecture-reviewer` | `architecture-review` |
| `security-reviewer` | `security-review` |
| `business-reviewer` | `business-review` |
| `reliability-reviewer` | `reliability-review` |
| `frontend-reviewer` when a frontend exists | `frontend-review` |

- **Claude Code.** Call the Agent tool with the role name as `subagent_type`. Each project subagent preloads its skill. Wait for every scheduled result. Resume a reviewer for targeted follow-ups if supported, or use a new call with the relevant scope and findings.
- **Codex.** Explicitly request native subagent workflows for the audit. Invoke the native spawn tool once per independent role, using a built-in exploration agent when offered. Assign the role in the task and instruct it to read the named skill under `.agents/skills/<skill>/SKILL.md` from the package root. Use fresh independent task context if supported. Wait for results and follow up through the native collaboration tools. Treat project scope and platform authorization as binding.
- **Fallback.** If delegation is unavailable or barred, perform separate in-session passes with the same skills. Record the reduced independence and unavailable tools. Do not claim agents ran. Leave material gaps visible and verify evidence independently from the initial reasoning where possible.

## 3. Cross-examination

Select all proposed CRITICAL and HIGH findings and material cross-domain claims for targeted challenge by a role other than the author. Send only the claim, evidence, and specific question. For example, have reliability test architecture's availability assumptions, frontend test business's onboarding assumptions against rendered journeys, or security check reliability's operational access assumptions. Ask for the strongest disconfirming evidence, alternate explanation, and missing premise. Give authors a targeted follow-up for gaps with a concrete source or read-only check. Preserve disagreement and original IDs. Stop when remaining uncertainty requires evidence outside scope, and record what would resolve it.

## 4. Verification

Start a fresh `findings-verifier` in Claude Code or a fresh Codex subagent assigned `findings-verification`. Never reuse an author as verifier. Supply evidence locations, sanitized claims keyed by ID, cross-examination evidence, snapshot and scope. Omit reviewer identities where practical and withhold proposed severity and confidence until the verifier has returned an independent judgment. Do not ship full reviewer transcripts. Ask the verifier to reopen sources, challenge claims, independently rate impact, and return a disposition for every ID. Compare dispositions with proposed ratings. Send material discrepancies or missing checks back for a focused reconsideration with evidence. When independence is unavailable, follow the verifier procedure in a separate pass and label the limitation.

## 5. Final assessment

Apply the report contract. Use the verifier's substantiated findings, merge verified duplicates under their canonical IDs, and drop rejected claims. Move evidence gaps to open risks or questions. If findings remain disputed, explain why and show how that uncertainty affects the verdict. Include coverage limits and give all eight verdict answers. Return the report in the conversation.
