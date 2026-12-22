# Agentic template

A starting point for projects where Claude Code or Codex does part of the work. It gives both tools the same instructions, so they plan, write code and report in the same way.

## How it works

You talk to one agent, the **orchestrator**. It drafts a plan, and once you approve, it carries the plan out. It does small steps itself and hands larger ones to an **executor**, a separate agent that sees only a written brief. A **reviewer**, which has not seen how the work was done, checks risky steps and the finished result. If a step fails three times, the orchestrator stops and reports to you.

Detailed instructions load only when they are needed, which keeps everyday use cheap.

## Contents

| Path | Purpose |
|---|---|
| `AGENTS.md` | Short instructions loaded in every session. `CLAUDE.md` links to it. |
| `.agents/skills/` | The guides: coding style, writing, planning and execution. `.claude/skills/` links to them. |
| `.claude/`, `.codex/` | Each tool's agent definitions and settings. |
| `plans/` | Plans and their progress. Created when needed and kept out of git. |

## Use it in a project

1. From this folder, copy everything except `README.md` into the project:

   ```bash
   rsync -av --ignore-existing \
     --exclude='/README.md' --exclude='/.git' --exclude='/plans' \
     --exclude='/.claude/settings.local.json' \
     ./ /path/to/your-project/
   ```

   This keeps the links and leaves files that already exist in the project unchanged. Add `--dry-run` to see what would be copied first. If the project already has one of these files, such as `AGENTS.md` or `.gitignore`, merge the template's version by hand.
2. Fill in the "This project" section of `AGENTS.md`.
3. Start Claude Code or Codex in the project and trust the folder when asked. Codex reads `.codex/` only in trusted projects.

## Examples

```text
Draft a plan for adding CSV export.
Execute the plan, and wait for my approval after each step.
Execute the plan unattended.
Continue the plan in plans/2026-01-15-csv-export.md.
Write a report on the results of the last experiment.
```

## Choose when it waits for you

Say it in your request, or set the `Approval` line at the top of the plan:

| Mode | When the agent waits |
|---|---|
| `each-step` | After every step |
| `risky-only` (default) | After each risky step |
| `end-only` | Only at the end, for unattended work |

In every mode, it also stops when a step fails three times, and asks before committing, pushing or deleting data.

## Change it

- Edit guides in `.agents/skills/`; both tools pick up the change.
- Agent instructions exist once per tool, in `.claude/agents/` and `.codex/agents/`. Change both together.
- The executor's effort is set in `.claude/agents/executor.md` and `.codex/config.toml`.
