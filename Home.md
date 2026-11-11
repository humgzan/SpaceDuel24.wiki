# Space Duel 24

This Wiki explains how to set up the development tools, work with the team, and build or program the PIC24 project.

## Start here

| Order | Page | What to do |
| --- | --- | --- |
| 1 | [Development Setup](https://github.com/humgzan/SpaceDuel24/wiki/Development-Setup) | Install Git, set your identity, configure VS Code, and clone the repository |
| 2 | [Build and Program](https://github.com/humgzan/SpaceDuel24/wiki/Build-and-Program) | Open the MPLAB project and check the compiler and device pack |
| 3 | [Team Workflow](https://github.com/humgzan/SpaceDuel24/wiki/Team-Workflow) | Create a branch, commit changes, open a PR, and merge reviewed work |
| As needed | [FAQ](https://github.com/humgzan/SpaceDuel24/wiki/FAQ) | Check common Git, project, and hardware integration problems |

## Read before writing code

| Document | Purpose |
| --- | --- |
| [Software Architecture](https://github.com/humgzan/SpaceDuel24/blob/main/docs/architecture.md) | Decide which module and file should contain a function |
| [Hardware Resources](https://github.com/humgzan/SpaceDuel24/blob/main/docs/resources.md) | Check pins, timers, interrupts, memory, and timing budgets |
| [Testing](https://github.com/humgzan/SpaceDuel24/blob/main/docs/testing.md) | Define test steps and record the actual results |

The technical documents live with the code so their changes can be reviewed in the same PR.

## Open the right folder

- In VS Code, open the repository root.
- In MPLAB X, open `SpaceDuel24.X/`.
- Keep `code/` next to `SpaceDuel24.X/`.

The current project is a scaffold. Its C files still need implementation before a complete firmware build.

[Repository](https://github.com/humgzan/SpaceDuel24) · [README](https://github.com/humgzan/SpaceDuel24/blob/main/README.md)

## Maintain these pages

Review page sources under `wiki/` through the main repository. Publish the merged text in the GitHub Wiki editor.

See [FAQ](https://github.com/humgzan/SpaceDuel24/wiki/FAQ) for page titles and publishing steps.
