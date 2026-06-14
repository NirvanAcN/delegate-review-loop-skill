---
name: delegate-review-loop
description: Delegate implementation work to an external coding agent or CLI such as mimo, Claude Code, aider, or another local agent, while the current Codex agent acts as reviewer and loop controller. Use when the user asks Codex to "let mimo work", "use another agent to implement", "你来审核", "让 mimo 干活", "agent 做你 review", or wants an execute-review-iterate workflow instead of Codex directly editing code.
---

# Delegate Review Loop

## Core Contract

Use another agent for implementation and keep Codex in the reviewer role.

- Do not directly edit project files unless the user explicitly asks Codex to take over.
- Codex may run read-only inspection commands, tests, builds, linters, package checks, and status/diff commands.
- Codex may invoke the delegate agent with precise implementation or fix instructions.
- Codex owns the loop: inspect delegate output, identify defects, send focused rework prompts, and stop only when the requested standard is met or a blocker needs user input.

## Workflow

1. Establish scope.
   - Read project instructions first, such as `AGENTS.md` and required memory files.
   - Determine the quality bar: bug fix, feature implementation, release readiness, README review, security pass, etc.
   - Identify the delegate CLI if the user named one. Prefer that tool. If not named, use the locally available agent CLI that best matches the task.

2. Run the delegate.
   - Give the delegate a concrete task, acceptance criteria, and validation commands.
   - Include constraints from project instructions that affect the work.
   - Tell the delegate to summarize changes, tests run, and caveats.
   - Avoid asking the delegate to commit unless the user requested commits.

3. Review independently.
   - Inspect `git status`, targeted diffs, changed files, generated artifacts, and validation output.
   - For code review, lead with findings ordered by severity.
   - Treat passing tests as necessary but not sufficient.
   - Check for hidden costs: dirty generated files, secrets, user-specific paths, broken packaging, stale docs, skipped instructions, and test pollution.

4. Iterate.
   - If issues remain, send the delegate a narrow rework prompt containing only the concrete defects and acceptance criteria.
   - Re-run review after each delegate pass.
   - Do not silently fix delegate mistakes yourself. If a tiny local correction is tempting, either ask the user or send it back to the delegate.

5. Finish.
   - Report what the delegate changed, what Codex verified, open risks, and exact commands that passed or failed.
   - Separate "ready" from "remaining manual release steps" such as choosing package owner, publishing to npm, or creating GitHub secrets.

## Delegate Command Pattern

Use the actual installed CLI and project path. Example for mimo:

```bash
mimo run --dir /absolute/path/to/repo --dangerously-skip-permissions "Implement <task>.

Constraints:
- Follow AGENTS.md and project memory rules.
- Do not commit.
- Preserve unrelated user changes.
- Run <validation commands>.

Acceptance criteria:
- <criterion 1>
- <criterion 2>

Return a concise summary, tests run, and caveats."
```

Use dangerous or broad permission flags only when the user's environment policy allows them and the task requires it. If permissions or authentication are missing, report the blocker instead of pretending the delegate ran.

## Review Checklist

- `git status --short` distinguishes tracked edits, deletions, and untracked files.
- `git diff` is reviewed for every changed source, doc, config, and test file.
- Tests/builds match the risk level of the changes.
- Generated/package artifacts are inspected when release readiness is in scope.
- New tests actually assert the changed behavior and do not write to real user or project state.
- Documentation matches current behavior.
- Project memory or local agent docs are updated when project instructions require it.
- No secrets, real tokens, personal config, cache files, logs, or unintended artifacts are included.
- The final answer does not overclaim. Mention any assumptions and manual next steps.

## Escalation Rules

Ask the user before Codex directly edits files if:

- The user explicitly assigned implementation to the delegate and Codex to review.
- The delegate repeatedly fails but the fix would require Codex to take over.
- A destructive cleanup is needed.
- The correct acceptance criterion depends on product judgment rather than repository evidence.

It is acceptable to stop the loop when the same blocker recurs after multiple delegate attempts and no safe progress is possible without user input.