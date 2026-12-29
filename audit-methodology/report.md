# Final report contract

Use the sections below in order. Lead with the decision and the reasons the audience needs to act. Give exact evidence in each finding record once and reference its stable ID elsewhere. Identify scope, revision or snapshot, coverage limits, verification method, and whether independent agents were available. Distinguish current evidence from target-environment assumptions.

1. **Executive assessment** — Product purpose, decision, and principal drivers. Include scope and coverage.
2. **Critical findings** — Full records for confirmed CRITICAL findings first, then confirmed HIGH findings with near-term decision impact under a separate label. State explicitly when no CRITICAL findings were confirmed.
3. **Technical architecture assessment** — Requirements fit, boundaries, coupling, change cost, and relevant verified findings.
4. **Security assessment** — Trust boundaries, exposure, controls, verification limits, and relevant verified findings.
5. **Reliability assessment** — Failure modes, recovery, deployment and operations, and relevant verified findings.
6. **Product and business assessment** — Customer problem, alternatives, differentiation, distribution and economics. Include a frontend subsection for projects with a UI. Cover rendered evidence, UX, accessibility, frontend engineering, and unverified visual concerns. Flag research gaps and distinguish commercial viability from mission or adoption goals when there is no revenue objective.
7. **Hidden risks** — Cross-domain dependencies and verified risks. Label retained open hypotheses with their prerequisites and the evidence required.
8. **Questionable architectural decisions** — Explain requirements, tradeoffs, alternatives, and what evidence would change the decision.
9. **What should be changed** — Group verified remedies by outcome and cite the findings.
10. **What should not be changed** — Identify evidence-backed strengths and proposed changes whose cost or risk exceeds their value.
11. **Unanswered questions** — Include unresolved contradictions and material evidence gaps. Specify whom or what to consult, how to verify, and what decision is blocked.
12. **Prioritized action plan** — Order immediate, next, and later work by material risk, dependencies and reversibility. Give suggested owner roles, linked findings or evidence gaps, and acceptance criteria.
13. **Final verdict** — Answer each question individually, with a finding ID, source, or explicit evidence gap.

## Verdict questions

- Is this project production-ready for the assessed environment and workload?
- Is the architecture appropriate for the observed or stated requirements?
- What is the biggest technical mistake?
- What is the biggest business risk?
- What assumption is most dangerous?
- What could cause the project to fail?
- What should be fixed immediately?
- What can safely wait, and what would change that priority?

Use **Ready**, **Ready with conditions**, **Not ready**, or **Undetermined** for production readiness. State the assessed environment, launch blockers, and material unverified operational prerequisites. A lack of confirmed findings alone does not establish readiness. When the evidence cannot support a comparative answer, state that limitation.

Retain provisional items only as open risks or questions. Exclude rejected and duplicate entries from the findings list, keeping a brief disposition summary when it affects a decision. If verification could not be independent, label that limitation and identify which conclusions remain provisional.
