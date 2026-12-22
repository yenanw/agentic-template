---
name: draft-plan
description: Create a plan file that agents can execute step by step. Use when the user asks for a plan or a task needs several dependent steps.
---

# Draft a plan

The plan is the shared memory of the task. A fresh agent should be able to carry out any step using only the plan and the repository.

## Process

1. Read the relevant code and documents.
2. Ask the user about choices that would change the plan. Settle routine choices yourself and record them under Decisions.
3. Write the plan to `plans/YYYY-MM-DD-<short-name>.md` using the template below. Follow the `write-report` skill for the wording, and `coding-style` for the design of any code.
4. Give the user the goal, the idea, the steps and any open questions, then wait for approval.

## Steps

Make each step a complete piece of work that can be checked on its own, with its tests and documentation included. Join steps that need the same context.

Give each step a tier:

| Tier | Use for | Who does it | Review |
|---|---|---|---|
| `small` | A quick, clear change | Orchestrator | Final review |
| `standard` | Most work | Executor | Final review |
| `risky` | Work that is hard to undo, easy to get subtly wrong, or that later steps depend on heavily | Executor | Its own review, then the final review if the plan has other steps |

Choose the approval mode with the user. The default is `risky-only`.

- `each-step`: wait for the user after every step.
- `risky-only`: wait after each risky step.
- `end-only`: run unattended and report at the end.

## Template

```markdown
# <Title>

Approval: risky-only
Status: draft | approved | in progress | stopped | done

## Goal
What we want to achieve and why.

## Idea
How it will work, in plain words.

## Decisions
- <choice>: <reason>

## Scope
What is included, and what is left for later.

## Steps

### 1. <Outcome of the step>
- Tier: standard
- Status: todo | in progress | awaiting approval | accepted | stopped
- Attempts: 0/3
- Work: what to do, and the context needed to do it
- Files: where to look and what is likely to change
- Done when: results that can be observed
- Checks: exact commands to run
- Evidence: filled in during execution

## Open questions
```
