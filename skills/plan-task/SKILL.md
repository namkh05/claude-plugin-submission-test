---
name: plan-task
description: Turn a task into a short, actionable checklist. Use when someone asks for a simple task plan, next steps, or a checklist rather than execution.
argument-hint: "[task to plan]"
---

# Plan a task

Turn the task below into a practical checklist. Plan only; do not carry out the
task, call tools, read or write files, or contact external services.

1. Use the supplied task, or the user's most recent explicit task if no argument
   was supplied. If neither exists, ask for a task and stop.
2. Keep the user's scope and constraints. For minor gaps, make a reasonable
   assumption; state it briefly only if it materially changes the plan. If a
   missing detail prevents a useful plan, ask one focused question and stop.
3. Write one short goal sentence, then 3-5 unchecked Markdown checklist items.
   Use fewer items for a trivial task. Start each item with an action verb, order
   prerequisites first, and describe a concrete outcome.
4. Make the final item a check that the requested outcome is achieved. Do not
   invent deadlines, tools, credentials, or requirements. Do not mark anything
   complete or claim work has been performed.

Task to plan:
$ARGUMENTS
