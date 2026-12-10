---
name: todo-list
description: The literal token /todo-list in the user's own message, at the start or mid-sentence, is the only trigger. Builds a Claude Code task list for that goal, then keeps it current until the work ends.
argument-hint: "[goal] — omit to track the work already under way in this conversation"
allowed-tools: TaskCreate, TaskUpdate, TaskList, TaskGet
---

# /todo-list

The Claude Code task list (`TaskCreate`, `TaskUpdate`, `TaskList`, `TaskGet`) is the single source of truth for progress, from this call until the work ends.

## Steps

1. **Sweep.** Run `TaskList`. Every existing task is either still live, or set to `completed` / `deleted`. Done when no stale task remains.
2. **Plan.** The goal is the argument, else the sentence around a mid-sentence `/todo-list`, else the work under way in this conversation. Split it into tasks of one outcome each, then `TaskCreate` each one:
   - `subject`: imperative.
   - `description`: ends on a **completion criterion**, an observable check (a command's output, a passing test, a file that exists).
   - `activeForm`: present continuous.
   - Order dependent tasks with `addBlockedBy`.

   Done when every part of the goal sits under a task.
3. **Work.** Take the lowest unblocked ID. `TaskGet`, then `in_progress`, one task at a time. Set `completed` only after you observe its criterion hold in this session. A failing check keeps the task `in_progress`; a blocker becomes a new task. Work discovered mid-run gets a `TaskCreate` the moment you find it.
4. **Close.** Run `TaskList`. Done when every task is `completed` or `deleted`; report the count completed and anything dropped, with the reason.
