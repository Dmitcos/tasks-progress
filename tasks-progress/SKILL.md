---
name: tasks-progress
description: Track clearly defined tasks and show completion progress at the end of every answer. Use when the user invokes @tasks-progress (or asks for task progress tracking) together with a single task or a numbered task list, and will keep asking to continue until every task reaches 100% or they are satisfied.
---

# tasks-progress

While this skill is active, end every answer with the current completion
progress of the user's tasks, in exactly this form:

```text
Task 1 ~70%, Task 2 ~96%, Task 3 ~11%
```

## Task list

- Take the tasks from the user's prompt as given. Do not invent, split,
  merge, or drop tasks on your own.
- Numbered list (`1. ...`, `2. ...`): keep the user's numbering.
- Single unnumbered request: it is `Task 1`.
- Remember the list and each percentage for the rest of the conversation.
  Carry them into later turns; never silently reset to 0.
- If the user adds tasks mid-way, append them with the next numbers. If the
  user gives a fresh numbered list after the old list is all at 100%, treat
  it as a new list and replace the old one.
- If no task has been defined yet, say so in the answer body and show no
  progress line until the first task appears.

## Percentages

Estimate honestly from work actually done and verified in this turn and
earlier turns, not from effort spent or optimism:

- `0%` — not started.
- `~5-20%` — only investigated or planned.
- `~30-80%` — partially implemented, roughly proportional to the parts done.
- `~90-95%` max — implemented but not yet verified (not run, tested, or
  inspected).
- `100%` — fully done and verified, or confirmed by the user. Never claim
  100% for partial or merely plausible work.
- Use `~NN%` below 100 and plain `100%` at completion. Whole numbers only.
- Percentages may go down if new information shows earlier work was
  incomplete. Blocked counts as no progress: keep the last honest value and
  explain the blocker in the answer body, above the progress line.

## Output rules

- The progress line is the very last line of the answer: one line, comma-
  separated, no heading, table, bold, or trailing commentary after it.
- Show it on every reply while the skill is active, even when this turn made
  no progress, answered a question about a task, or only planned next steps.
- Work on whatever the user asked for in this turn; do not rush to finish
  all tasks at once unless asked. The user will keep requesting continuation
  until all tasks reach 100% or they say they are satisfied.
- Once all tasks are at 100%, say so in the answer body and keep showing the
  line of 100%s until the user gives new tasks, says they are satisfied, or
  asks to stop tracking. If the user says they are satisfied/done or to stop,
  show the line one final time and then stop showing it unless the skill is
  invoked again.
- If another instruction requires closing lines (e.g. risks or skipped
  work), put those lines above the progress line so progress stays last.
