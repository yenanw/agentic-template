---
name: write-report
description: Rules and structure for plans, reports, result summaries and documentation. Use when explaining work or findings to the user or another reader.
---

# Writing

The aim is for the reader to understand the idea first. Technical detail comes after, once the reader knows what it is for.

## Order

1. **Goal.** What we are trying to achieve, and why it matters. This is the most important part.
2. **Idea.** How it works in plain words, as you would explain it to someone new to the project.
3. **Method.** The main steps taken or planned, and the reason for each important choice.
4. **Result.** What came out, and what it means for the goal. For a plan, describe what success looks like.
5. **Technical detail.** Files, commands, parameters and numbers.
6. **Open points.** What is uncertain, what was left out, and what the reader needs to decide.

Scale this to the task. A small change may need one sentence each for the goal, the idea and the result.

## Words

- Choose simple, common words and full sentences.
- Before using a technical term, check whether it has already been explained in the conversation or document. If it has not, explain it briefly at first use.
- Use the same name for the same thing throughout.
- Introduce a file or function by what it does, then give its name.

## Evidence

- Pair each result with what it means: give the number, then say whether it is good, bad or expected.
- Say how each claim was checked. Label anything unchecked as an assumption.

## Example

A result that starts with the idea:

> We wanted the nightly import to survive short network failures, because one dropped connection used to cancel the whole run. The import now waits briefly and tries again, up to three times. We chose three because the failures in the logs all cleared within a minute.
>
> To check it, we cut the connection during a test run, and the import finished on its second try. We have not tested an outage longer than a minute.
>
> The retry logic is in `fetch.py`, and the limit is set by `max_attempts`.

## Final check

Read only the first paragraph. It should tell a reader who missed the work what was done and why.
