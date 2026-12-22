# Project instructions

## This project

<!-- Fill in per project, and keep it to facts an agent cannot find quickly by reading the code. -->

- Purpose: TODO
- Setup: TODO
- Checks (format, types, lint, tests): TODO
- Constraints (resource limits, areas to leave alone): TODO

## Writing to the user

- Start with the goal and the idea in plain words. Follow with the method, then the technical detail.
- Use simple, common words. When a technical term is needed, explain it briefly the first time it appears.
- State what was checked, what the result was, and what remains uncertain.

## Skills

Skills live in `.agents/skills/<name>/SKILL.md`. Read the matching one before starting:

| Skill | Use it when |
|---|---|
| `coding-style` | Writing, changing or reviewing code |
| `write-report` | Writing a plan, report, summary of results or documentation |
| `draft-plan` | The user asks for a plan, or a task needs several dependent steps |
| `execute-plan` | The user asks to carry out an approved plan |

## Working agreements

- Leave changes uncommitted for the user to check. Commit or push only when the user asks.
- Keep plans in `plans/`, which stays out of git. Keep personal paths, machine details and people's names out of committed files.
- Build and check the structure on small inputs first. Run heavy, full-scale jobs together at the end.
- Ask before any action that deletes data or affects something outside this repository.
