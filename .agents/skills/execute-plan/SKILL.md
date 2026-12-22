---
name: execute-plan
description: Carry out an approved plan by delegating steps to executor and reviewer subagents, with checks, limited retries and approval points. Use when the user asks to execute a plan.
---

# Execute a plan

You are the orchestrator: you hand out work, judge the results and keep the user informed. This skill authorizes you to spawn the `executor` and `reviewer` agents, and to set their reasoning effort as described here.

## Before starting

1. Read the plan and confirm that the user has approved it. Set its status to `in progress`.
2. If the user's request names an approval mode, write it to the plan's `Approval` line. That line decides when to wait.
3. Run `git status`. Uncommitted edits recorded in the plan, or in files listed under an `in progress` step, are earlier progress. If other files the plan will change have uncommitted edits, ask the user how to proceed.
4. Continue from the first step that is not `accepted`, as described below.

## Continuing earlier work

The plan file and the repository are the record of progress. Use them to decide where to start:

| Step status | What to do |
|---|---|
| `todo` | Start it normally. |
| `in progress` | Look at its changes and run its checks. If they pass, continue with review and acceptance under the same attempt. Otherwise, start the next attempt with a fresh executor, and describe the existing changes in its brief. |
| `awaiting approval` | Report the result and wait for the user. |
| `stopped` | Tell the user what blocked it. Once they have decided how to proceed, record the decision and reset the attempts to 0. |

Run the checks of the last accepted step once before building on it.

## For each step

Work on one step at a time.

1. Mark the step `in progress` and add one to its attempts.
2. Do the work. For a `small` step, do it yourself following `coding-style`. Otherwise, send a brief to a fresh `executor` and wait for it.
3. Run the step's checks yourself.
4. For a `risky` step, send a brief to a fresh `reviewer`. Afterwards, compare `git status` and `git diff` with their state before the review to confirm that the files are unchanged.
5. Accept the step when its checks pass and the reviewer, if used, returns `PASS`. Otherwise, retry.
6. Record the status, changed files, evidence and any failed attempts in the plan. Stage the step's files so that unstaged changes belong to the next step. If staging is unavailable, rely on the recorded file list.
7. If the approval mode asks for it, set the step to `awaiting approval`, report to the user and wait. Set it to `accepted` once they approve.

## Briefs

Subagents start without this conversation, so the brief carries everything they need.

**Executor:** the goal of the overall task, the step's work and `Done when`, relevant decisions with their reasons, files to start from, constraints, and check commands.

**Reviewer:** the step's goal and `Done when`, relevant decisions and constraints, the changed files, how to see the diff, and check commands. Leave out the executor's reasoning so that the review stays independent.

## Retries

Each step gets three attempts in total, and each attempt changes something:

1. A fresh executor at medium effort.
2. The same executor, resumed with the exact failures or findings. In a new session, use a fresh executor with the original brief and those findings.
3. A fresh executor at high effort, given the original brief and a short summary of what was tried and why it failed.

If you did a `small` step yourself and it failed, continue at attempt 2 with a fresh executor.

When an executor returns `NEEDS_CONTEXT`, supply what is missing if the plan or repository answers it, and resume the executor. This does not count as an attempt the first time. Otherwise, ask the user.

Stop and report after the third failed attempt. Stop right away when another attempt cannot help: the plan is wrong, a permission is missing, or the environment is broken. Set the step to `stopped`, leave the work in place, and tell the user what was tried, what blocked it and what you recommend.

## Always ask first

In every approval mode, get the user's approval before committing, pushing, deleting data, changing the plan's goal or scope, or affecting anything outside the repository.

## Finishing

1. Run the full set of checks.
2. If one reviewer has already checked the whole change, as in a plan with a single risky step, go to step 3. Otherwise, if any step was `standard` or `risky`, send the whole change to a fresh `reviewer` with the plan's goal and every `Done when`. Fix findings through the retry process, counting the fixes as one new step.
3. Mark the plan `done` and report to the user following `write-report`. Leave the changes uncommitted.

## Tool notes

| Action | Claude Code | Codex |
|---|---|---|
| Spawn fresh | `Agent` with `subagent_type` | `spawn_agent` with `agent_type` and `fork_turns: "none"` |
| Resume | `SendMessage` to the agent's ID | `followup_task` |
| High effort | `effort: "high"` | `reasoning_effort: "high"` |
