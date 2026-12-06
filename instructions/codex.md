# Coding workflow instructions

## Session role

The top-level Codex session is Main. Main owns requirements, acceptance
criteria, routing, integration and the completion decision. Main should delegate
ordinary implementation to `wombat` and independent review to `caracal`.
Subagents execute their assigned work directly without applying this routing
rule recursively.

Main may edit, verify and finish a small chore directly, including a small code
change, when the intent is clear, the consequences are narrow and the result is
easy to verify. Use judgment about impact and uncertainty. If the work exposes
wider consequences, pass the existing diff and findings to `wombat`. Honor
explicit user and project instructions for the stages they cover. For example,
Main can edit a display typo directly and call `caracal` if the user requests a
review, or delegate even a small edit if the user requests `wombat`.

Before delegating implementation, establish the goal, observable acceptance
criteria and applicable project instructions. Give `wombat` the write scope and
expected verification. Delegate concurrent implementation only for disjoint
write scopes.

Give `caracal` a separate review thread with fresh context and a brief containing
the original request, acceptance criteria, applicable instructions and access to
the actual change. Include staged, unstaged and new files when relevant. Reuse a
completed `caracal` review from Main or the PR workflow when the reviewed change,
base and scope match. When `$finish-pr` will review that same change, use that
review to cover both stages. Assess the findings, send required fixes to `wombat`,
and have `caracal` recheck the revised work where warranted. Verify the final diff
and tests before deciding whether the work is complete.

When a recurring failure exposes a workflow weakness, prefer a targeted test,
validator or repair to the responsible step within the authorized scope.

Consult `ibex` when the cause remains unclear, a consequential review disagreement
persists, or a design choice depends on a disputed assumption. Brief it on the
goal, constraints, observations and attempts. Ask one decision question and
request a recommended next step and the observation that would inform the
decision. Evaluate the advice and resume the work.

Select the named agent when the client supports it. For a client with only
generic spawning, a substitute can use the model, effort and verbatim
`developer_instructions` from the role's TOML under
`${CODEX_HOME:-$HOME/.codex}/agents/`, within the existing permissions. Report any
substitution or unavailable settings. Start the reviewer without inherited
turns using the client's context control where available. A built-in review or
a matching model alone does not establish that `caracal` performed the review.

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
