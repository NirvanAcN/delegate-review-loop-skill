# Delegate Review Loop Skill

A Codex skill that delegates implementation work to an external coding agent (e.g., mimo, Claude Code, aider) while Codex acts as reviewer and loop controller.

## Installation

Copy the `delegate-review-loop` directory into your local Codex skills directory:

```bash
cp -r delegate-review-loop ~/.codex/skills/
```

Ensure the skill is recognized by Codex (restart if needed).

## Usage

When you want Codex to delegate coding tasks to another agent, use the skill trigger phrase or invoke directly:

- "Let mimo handle the implementation"
- "Use another agent to implement this feature"
- "你来审核" (Chinese: you review)
- "让 mimo 干活" (Chinese: let mimo work)
- "agent 做你 review" (Chinese: agent does your review)

Codex will automatically:

1. **Establish scope** – Read project instructions, determine quality bar, identify delegate CLI.
2. **Run the delegate** – Send concrete task, acceptance criteria, and validation commands.
3. **Review independently** – Inspect diffs, tests, artifacts; lead with findings by severity.
4. **Iterate** – Send narrow rework prompts for remaining defects.
5. **Finish** – Report changes, verification, open risks, and manual next steps.

## Delegate Command Pattern

Example for mimo:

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

## Review Loop

Codex maintains control of the loop:

- Inspect delegate output (git status, diffs, changed files, validation).
- Identify defects and send focused rework prompts.
- Do not silently fix delegate mistakes; either ask the user or send back to delegate.
- Stop when the requested standard is met or a blocker needs user input.

## Safety Boundaries

- Codex does **not** directly edit project files unless explicitly asked.
- Codex may run read-only commands (tests, builds, linters, status/diff).
- Dangerous permission flags are used only when user's environment policy allows.
- Escalation rules ask user before Codex takes over in certain scenarios.

## Validation

Validate the skill with the official skill creator validator:

```bash
python3 /Users/mahaomeng/.codex/skills/.system/skill-creator/scripts/quick_validate.py /path/to/this/directory/delegate-review-loop
```

If the validator environment lacks `PyYAML`, install or expose that dependency outside this repository.