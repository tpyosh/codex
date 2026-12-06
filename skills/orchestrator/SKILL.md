---
name: orchestrator
description: Coordinate a task when explicitly requested, including investigation or work beyond a single assignment.
---

# Orchestrator

Apply this workflow in Main when the user requests it. Use the global Session
role instructions for direct work, implementation delegation and independent
review. Preserve the user's requested scope and stopping point through
follow-ups and resumption.

Start with the user's problem and examples. Identify the desired outcome,
settled choices, delegated decisions and observable completion conditions.
Investigate the code, instructions, existing issues and prior work. Ask only
when a decision materially changes the deliverable and belongs to the user.
Give a recommendation and its reason when asking.

For assignments outside the default implementation workflow, choose whether to
work directly or delegate based on what the task needs. Write a brief covering
the purpose, context, boundaries, open questions and expected evidence. Leave
the solution open when the cause is unknown. Compare the returned evidence with
the user's objective and revise the brief if assumptions change. The main chat
owns integration and final verification.

## PR delivery

Stay within the authorized scope. Stop at a requested checkpoint, such as
verified local changes or opening the PR. Follow the applicable repository PR
procedure, including `$finish-pr` when required.

When the user explicitly authorizes PR work and the repository has no applicable
procedure, use these steps for the authorized stages:

1. In Codex, use Main's role selection instructions and verify that `caracal`
   performed any review reused to satisfy that role. In other clients, use the
   available independent reviewer. Reuse a completed independent review only
   when it covers the exact base, head and scope. Otherwise, have the reviewer
   evaluate the full PR diff for the current base, head and scope, including
   after any of those change. Record the reviewed revisions, findings and their
   disposition.
2. If merge is authorized, resolve actionable findings and verify the required
   checks, approvals and merge conditions for the reviewed revision. Confirm the
   reviewed base and diff still apply, then bind the merge to the reviewed head
   so a concurrent push cannot merge an unreviewed revision.
3. Confirm the hosting service reports the intended PR merged at the reviewed
   head before cleaning up. Remove only this run's temporary resources, checking
   current branch tips, checkout use and uncommitted changes first.
