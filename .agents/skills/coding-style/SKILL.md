---
name: coding-style
description: Rules for structuring, typing, documenting and formatting code in any language. Use when writing, changing or reviewing code.
---

# Coding style

The aim is a project that reads as a set of independent modules, where each piece has one clear purpose and can be understood on its own.

In an existing project, follow its established layout and apply these rules to the code you add or change. Propose larger restructuring to the user as a separate task.

## Project: modules joined by glue

- Compose the project from modules, each covering one area of responsibility.
- Use the top-level code as the glue: it connects modules by passing the output of one to the next.

## Module: one purpose

- Include only what serves the module's own purpose. A data processing module transforms the data it is given. Where that data comes from belongs to data collection, and where the result goes is up to the caller.
- Divide a module into submodules when it holds distinct kinds of things. Put the interface they share at the module's top level.

```text
algorithm/
  README.md
  interface.py      # what every algorithm offers to callers
  search/           # one kind of algorithm
  optimization/     # another kind
```

To test a boundary, describe the module in one sentence. If the sentence needs "and also", split it.

## File: one responsibility

- Give each file a single purpose. Classes and functions can share a file when they all serve that purpose.

## Logic: pure core, I/O at the entry

A pure function depends only on its arguments and affects nothing except its return value.

- Write the logic as pure functions as far as possible.
- Place data loading, input validation, and other I/O as close to the entry point as possible: in the CLI command, or in the module's primary function when it exposes just one.
- Convert raw input into typed, validated objects at the entry, so the logic can rely on them.

```python
def main(path: Path) -> None:                # entry: load, validate, output
    readings = load_readings(path)
    print(summarize(readings))


def summarize(readings: list[Reading]) -> Summary:   # logic: pure
    ...
```

## Types

- Type code as fully as the language allows, including function inputs, outputs and shared data structures.
- Represent structured data with named models. In Python, add type hints throughout, use Pydantic where data needs validation, and use dataclasses for simple internal values.

## Documentation

Each level adds detail to the one above it:

| Level | Where | Content |
|---|---|---|
| Project | Top-level `README.md` | What each module does, and examples of using the program |
| Module | `README.md` in the module | What each file does |
| File | Top of the file | What the file does, in slightly more detail |

Update the affected levels in the same change as the code.

## Comments

- Keep comments brief.
- For a function or class whose use is not obvious, describe its purpose, expected input and expected output.
- Inside a function, comment the lines that are obscure and explain why they are needed.

## Formatting

- As the last step, run the project's formatter on the files you changed. If none is configured, use the language's common one when it is available, such as Black for Python.
