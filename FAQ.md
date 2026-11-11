## Git says "Please tell me who you are"

Set your commit identity in the VS Code terminal. Use your name and an email verified in your GitHub account.

```powershell
git config --global user.name "Your Name"
git config --global user.email "your_verified_email@example.com"
```

Check the values, then retry the commit.

```powershell
git config --global --get user.name
git config --global --get user.email
```

A personal or university email works. For privacy, copy the exact GitHub-provided `noreply` address from **GitHub → Settings → Emails**.

## I can clone the repository but cannot push

Public access allows cloning. To push to this repository, accept the collaborator invitation and sign in with the invited GitHub account.

If the branch is `main`, check its branch rules. Publish a feature branch and open a PR.

## What is the difference between Commit, Push, Pull, and Sync?

| Action | Meaning |
| --- | --- |
| Commit | Save a local checkpoint |
| Push | Upload local commits |
| Pull | Download and integrate remote commits |
| Sync Changes | Pull, then push |

A local commit becomes visible to teammates after it is pushed.

## Should I work directly on main?

Start from the updated `main` and create a feature branch. Use the process in [Team Workflow](https://github.com/humgzan/SpaceDuel24/wiki/Team-Workflow).

If you edited files on `main` but have not committed, create and switch to a feature branch before committing. The edits normally stay in the working tree.

If you already committed on `main`, keep the commit and ask for help moving the work to a feature branch before changing history.

## Why does MPLAB X not show a new file?

Add the file to the project using **Add Existing Item...**. Select a relative path and keep the original source location.

Commit the updated `SpaceDuel24.X/nbproject/configurations.xml` with the new file.

## Why does the compiler say a header is missing?

Check the filename, capitalization, and XC16 include directories. For example, `joystick.h` is in `../code/joystick` relative to the MPLAB project.

See [Build and Program](https://github.com/humgzan/SpaceDuel24/wiki/Build-and-Program).

## Why is the build missing main?

The initial `code/app/main.c` is an empty placeholder. Implement the program entry point before expecting the firmware to link.

## Why are build and private folders missing after cloning?

They are ignored by Git. MPLAB X creates build outputs and local settings as needed.

The shared project XML and source files must be present.

## Why did an empty folder disappear?

Git tracks files. Add a document or a small placeholder such as `.gitkeep` if an empty directory needs to appear after cloning.

## Why does the display setup stop the joystick ADC from working?

The supplied display code writes `AD1PCFG = 0xFFFF`. During integration, move pin-mode configuration to board setup and preserve the joystick analog channels.

Check [Hardware Resources](https://github.com/humgzan/SpaceDuel24/blob/main/docs/resources.md) before changing shared registers.

## Can I change pins or timers for my module?

Discuss the change with affected modules first. Update the resource table, pin map, wiring diagram, and affected tests together.

## Can I open a PR before hardware testing?

Yes. Use a draft PR for unfinished work. Record the build result and mark missing hardware tests as `Not run` or `Blocked`, with the reason.

## Why can I not delete my merged local branch with git branch -d?

First switch to `main` and pull. A squash or rebase merge can cause Git to treat the old feature branch as unmerged.

Check the PR, commits, and local work before deleting the branch another way.

## What belongs in the Wiki and the repository docs?

| Location | Contents |
| --- | --- |
| GitHub Wiki | Development setup, team workflow, build and programming steps, and common questions |
| `docs/architecture.md` | Module responsibilities and interface agreements |
| `docs/resources.md` | Pin assignments, peripheral use, and resource budgets |
| `docs/testing.md` | Test procedures and results |

Update the repository docs in the same pull request as related code or hardware changes.

## How do I update a Wiki page?

Open the page and select **Edit**. Add a short edit message, then select **Save page**. Use the page history to review earlier edits.

[GitHub Wiki editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
