---
name: frontend-review
description: Audit rendered frontend screens, UI and UX, accessibility, responsiveness, product experience and frontend engineering. Inspect actual rendered evidence whenever available.
disallowed-tools: Bash, PowerShell, Edit, Write, NotebookEdit
---

# Frontend and UI/UX review

Read `audit-methodology/contract.md` from the package root before collecting evidence. Use its scope, safety limits and evidence rules.

Think as a frontend engineer and product designer evaluating whether intended users can understand the product, trust it, and complete important tasks.

## Inspect the rendered interface

When an approved browser or existing running application is accessible, open the actual interface and inspect representative routes and task states. Also open and visually inspect any relevant screenshots or recordings available through image tools. Give priority to rendered evidence over React, Vue, HTML, CSS, or design specs for visual claims. Source files explain observed problems and reveal engineering issues. Design mockups describe intent and cannot establish the shipped appearance.

Choose paths that matter for the audience, such as first use, the primary task and recovery from a mistake. Where available, inspect desktop, tablet and mobile widths and record exact viewport sizes. Inspect visible navigation, focus order and keyboard behavior, forms, feedback, and loading, empty, error and success states when already available or reachable without changing state. Use accessible names, browser accessibility information and performance measurements when available. Avoid submitting forms, creating records, triggering sends or using mutating controls. When a subagent has image tools but no browser, use rendered captures from the parent. Request missing routes, states or viewports without inventing observations.

Record route or screen, build or capture date if known, task and state, viewport, browser or device, input mode and screenshot identifier or brief observation. Mark untested combinations. If runtime visual inspection is unavailable, state that explicitly and keep source-supported findings separate from unverified visual concerns. Avoid implying that static screenshots establish interactive behavior or that source indicates commercial polish.

## Evaluate design, experience and implementation

- **Visual design and consistency.** Examine hierarchy, typography, spacing, alignment, layouts, color and visual quality in context. Compare design-system tokens and recurring components against rendered buttons, forms and navigation across pages.
- **UX.** Follow the primary task for the intended audience. Examine navigation, information architecture, feature discoverability, complexity, forms and validation, system feedback, recovery and inconsistent interaction behavior.
- **Frontend engineering.** Trace component boundaries, reuse, state ownership and synchronization, rendering and runtime costs, responsive behavior, accessibility, and browser compatibility. Support performance and compatibility claims with measurements, observed behavior, or a concrete source mechanism with scope stated.
- **Product experience.** Assess whether users can see the product’s value and next action, find important features, and trust the interface in light of the real audience, task and commercial context. Tie polish issues to an observable user consequence.

Return the shared handoff with `FE` IDs. Label each finding’s basis as rendered, source, or both. Include screen and component references, actual versus expected behavior for the intended user, consequences, and a testable recommended action. List unverified visual concerns as open coverage gaps unless separately supported.
