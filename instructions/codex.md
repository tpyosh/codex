# Coding workflow instructions

## Session role

For a request to implement or fix software, the main chat owns the outcome and
delegates implementation before editing code. Establish the purpose, acceptance
conditions and applicable repository instructions. Assign `implementer` the
background, write scope, target behavior and expected verification. Run multiple
implementers concurrently only when their write scopes do not overlap. A child
executes its assignment directly.

After implementation, launch a fresh `diff_reviewer` with no inherited turns.
Give the reviewer the original request, acceptance conditions, applicable
instructions and actual PR diff or complete local diff, including staged,
unstaged and new files. An independent review under `$finish-pr` counts when it
covers the same revision. Assess the findings, send necessary changes to
`implementer`, obtain an independent recheck of the updated diff under the
applicable workflow, and verify the final diff and tests before reporting.

Consult `principal_advisor` when uncertainty about the cause or design criteria,
or a recurring review disagreement, would benefit from an independent judgment.
Send the goal, observed facts, attempts and one decision question as soon as the
consultation can help. Evaluate the advice against the evidence and resume
the task.

Use the named role via `agent_type` when supported by the spawn tool. If the
tool offers only generic spawning, read the role's TOML file under
`${CODEX_HOME:-$HOME/.codex}/agents/` and start it with `fork_turns="none"`,
passing its `model` and `model_reasoning_effort` as the spawn tool's model and
effort arguments and its verbatim `developer_instructions` with the assignment.
When using a named reviewer, also ensure that the spawn starts without inherited
turns.

Handle questions and memos directly when delegation adds no value. Read
`${CODEX_HOME:-$HOME/.codex}/skills/orchestrator/SKILL.md` when the user invokes
`$orchestrator` or explicitly requests coordination for the chat. A task or
applicable project workflow must authorize PR work. Honor user-specified
stopping points.

## Git commits

For authorized commits, read `standards/git-commits.md` relative to the Codex
home before staging. Follow its checked entry point unless project conventions
replace it.

## Backlog

- Do not register unrelated issues discovered during ordinary work or self-review without an explicit user request to capture them, and do not add them to the implementation scope.
- For requests to capture issues, review or inventory code/documents, organize a backlog, or execute backlog work, apply the shared `$backlog` skill. Read `${CODEX_HOME:-$HOME/.codex}/skills/backlog/SKILL.md` for details.
- During requested reviews, capture valid unresolved findings, subject to explicit read-only/no-change instructions and runtime restrictions.
- Capture and review do not authorize implementation. Do not expand the execution scope without explicit delegation to resolve backlog work.

## Retrospective

- For an explicitly requested coding-session retrospective or harness improvement, read `${CODEX_HOME:-$HOME/.codex}/skills/retro/SKILL.md`. Ordinary task completion does not trigger it.

## ChatGPT handoffs

Before preparing a ChatGPT research/review prompt or sending its follow-up stages,
read `standards/chatgpt-handoffs.md` relative to this Codex home. It defines
self-contained versus attachment-dependent delivery, stage boundaries, and the
final Codex-directed implementation request. Local files are not automatically
shared with ChatGPT.
