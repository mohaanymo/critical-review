# critical-review

A read-only audit package for Claude Code and Codex. It assesses requirements fit, production readiness, architecture, security, reliability, business viability and the rendered product experience. The report links decisions to evidence and shows where missing evidence prevents a verdict.

## Install

`critical-review` needs the six other skills, the six subagents and `audit-methodology/`, so install the whole package, not one folder.

```sh
git clone https://github.com/mohaanymo/critical-review.git
cd critical-review
```

### Into one project

Run from the clone, with `P` set to your project root. Files with the same name are overwritten, so check for collisions first.

```sh
P=/path/to/project
cp -r audit-methodology "$P"/
mkdir -p "$P"/.claude "$P"/.agents
cp -r .claude/skills .claude/agents "$P"/.claude/   # Claude Code
cp -r .agents/skills "$P"/.agents/                  # Codex
```

Then add the audit section of `AGENTS.md` to the project's `AGENTS.md`.

### For every project (Claude Code)

```sh
mkdir -p ~/.claude
cp -r audit-methodology .claude/skills .claude/agents ~/.claude/
# point the skills and agents at the global copy of the methodology
for n in .claude/skills/*/SKILL.md .claude/agents/*.md; do
  f="$HOME/${n}"
  sed -i.bak \
    -e "s#\`audit-methodology/\([a-z]*\)\.md\`#\`$HOME/.claude/audit-methodology/\1.md\`#g" \
    -e "s#the shared contract from the package root given in the task. If no package root is given, look for it in the current project#the shared contract at \`$HOME/.claude/audit-methodology/contract.md\`#" \
    -e "s# from the package root before# before#" \
    -e "s# from the root where this package is installed#. The package root is $HOME/.claude#" \
    "$f" && rm "$f.bak"
done
```

Start a new client session after installing.

## Skills and roles

| Skill | Claude Code subagent | Responsibility |
| --- | --- | --- |
| `critical-review` | Main conversation | Discover the project, delegate, cross-examine, verify and report. |
| `architecture-review` | `architecture-reviewer` | Trace system boundaries and test architecture against requirements, likely changes and scaling constraints. |
| `security-review` | `security-reviewer` | Trace defensive controls and establish the evidence for real exposure. |
| `business-review` | `business-reviewer` | Evaluate customer value, competition, pricing, distribution, costs and sustainability. |
| `reliability-review` | `reliability-reviewer` | Trace likely failures, integrity risks, recovery and operational readiness. |
| `frontend-review` | `frontend-reviewer` | Inspect rendered screens and user journeys, then trace relevant frontend implementation. Included automatically when discovery finds a frontend. |
| `findings-verification` | `findings-verifier` | Reopen evidence, test counterexamples, assign severity and remove duplicates. |

The orchestrator gives each reviewer the same project snapshot and role-specific scope. Reviewers investigate independently and send evidence-backed findings. A reviewer from another domain challenges severe or cross-domain claims. A fresh verifier checks each candidate, assigns an independent severity and records its disposition. The main conversation consolidates the verified findings, evidence gaps, action plan and final verdict.

## Claude Code

Open Claude Code at the project root. Use `/agents` to inspect the configured project reviewers and type `/` to see the skills. Invoke the project audit in the main conversation, where the Agent tool is available.

```text
/critical-review Audit the current worktree for production readiness. Assess our initial launch and include the admin UI.
```

Run a focused audit with `/architecture-review`, `/security-review`, `/business-review`, `/reliability-review`, or `/frontend-review`. Give it the relevant scope. For a focused audit in a separate context, ask Claude to delegate to the corresponding named subagent. Use `/findings-verification` with a candidate list, evidence references and target snapshot, or ask Claude to send those materials to the findings verifier in a fresh context.

Project subagents preload their corresponding skills and use explicit read/search tool lists. Business and security can also read public evidence through web tools where permissions allow. The main skills block command execution and common file mutation tools for the active turn. The audit contract governs state changes across tools. For a more constrained session with the built-in tools, launch:

```sh
claude --tools Read,Grep,Glob,Skill,Agent,WebSearch,WebFetch,AskUserQuestion --strict-mcp-config
```

Use your normal tool settings if you need an approved read-only browser integration. The restricted tool list above can still inspect existing screenshot files. See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) and [custom subagent documentation](https://code.claude.com/docs/en/sub-agents).

## Codex

Launch `codex --sandbox read-only` from the project root. Select a skill with `$` or `/skills` where supported. Explicitly request subagents to run the independent phases.

```text
$critical-review Audit the current worktree for production readiness. Use independent subagents for the domain reviews and a fresh subagent for verification.
```

For a focused review, use `$architecture-review`, `$security-review`, `$business-review`, `$reliability-review`, or `$frontend-review` and add the scope. Use `$findings-verification` with the findings and source evidence. Codex uses its native subagent facility and assigns each role by loading the matching Codex skill. Where delegation is unavailable, the orchestrator runs separate passes and discloses the reduced independence. See the [Codex skills documentation](https://developers.openai.com/codex/skills) and [Codex subagent documentation](https://developers.openai.com/codex/subagents).

## Rendered UI evidence

Provide a URL for an existing interface that may be viewed within scope, or point the reviewer to local screenshots from the assessed build. Include the assisted tasks, route, viewport, browser or device, and relevant states when known. For interactive review, provide read-only browser access. A frontend subagent can visually inspect local screenshots with Claude Code’s Read tool. If browser access exists only in the main session, the parent gathers neutral captures for the reviewer before investigation. When only source is available, the report identifies code-based findings and lists unverified visual concerns separately.

```text
/frontend-review Inspect the rendered checkout and onboarding screens in audit-inputs/ui/. Cover keyboard use only where browser evidence is available.
```

## Maintain the package

Edit the shared contracts once. Keep the bodies of the two skill copies identical. Claude Code skills also have a tool-blocking field in their frontmatter. Each domain subagent preloads its matching Claude skill, so domain methodology changes belong in the skill rather than the agent definition. Reviewers return their work in the conversation. Keep audit reports and evidence outside the package unless storage is explicitly requested.
