---
name: orchestrator
description: Coordinate a task when explicitly requested, including investigation or work beyond a single assignment.
---

# Orchestrator

Apply this workflow in the main chat when the user requests it. Follow the
global Session role instructions for implementation delegation and independent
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

When the task or repository workflow authorizes PR work, follow the applicable
PR procedure, including `$finish-pr` when required. Otherwise finish at the
requested local result.
