Complete [Development Setup](https://github.com/humgzan/SpaceDuel24/wiki/Development-Setup) before using this workflow.

## Daily development

Use a separate branch for each feature or fix. Keep `main` ready for the rest of the team to use.

### Step 1. Update main

Before switching branches, save your work and check Source Control. Commit it on your feature branch or stash unfinished changes.

1. Click the branch name in the lower-left corner of VS Code.
2. Switch to `main`.
3. Run **Git: Pull** from the Command Palette.

The terminal equivalent is:

```powershell
git switch main
git pull --ff-only origin main
```

If the fast-forward pull fails, inspect the local commits before continuing.

Use **Pull** when you want to download changes. **Sync Changes** pulls and then pushes, so check the branch and outgoing commits before using it.

### Step 2. Create a feature branch

Click the current branch name and select **Create new branch...**.

Use a name such as:

```text
feature/joystick-calibration
feature/display-renderer
feature/game-collision
feature/audio-pwm
fix/display-clipping
docs/testing-guide
```

Create the branch from the updated `main`. After making the first commit, use **Publish Branch** to push it to GitHub.

### Step 3. Write and test the change

Follow [Software Architecture](https://github.com/humgzan/SpaceDuel24/blob/main/docs/architecture.md) when deciding where code belongs.

Before changing shared pins, timers, PPS, configuration bits, or public interfaces, discuss the change with the team. Update the resource table and affected callers in the same change.

For firmware changes:

1. Save the source files in VS Code.
2. Build the project in MPLAB X.
3. Run the relevant module and integration tests.
4. Record the result in `docs/testing.md`.

If hardware is unavailable, record the build result and mark the hardware test as `Not run`. An unfinished change can be shared through a draft PR.

### Step 4. Review and stage files

Open Source Control with `Ctrl+Shift+G`.

1. Click each changed file to inspect its diff.
2. Check that all changes belong to the current task.
3. Stage the intended files using the `+` button.
4. Check **Staged Changes** before committing.

Include shared MPLAB project changes when files were added or moved. Build outputs and machine-specific settings should be covered by `.gitignore`.

### Step 5. Prepare the commit message

Press `Ctrl+Shift+P` and run `Conventional Commits`. **OR**, press the GUI `circle icon` at the top of the source control panel.

**Here are the step-by-step instructions to commit:**

- Step 1/6 (Select the type): Select the type for this submission. For example, choose `feat` for a new feature, or `fix` for a bug fix. Choose docs when you only make a change to the docs directory.
- Step 2/6 (Select the scope): Select or enter the module name corresponding to this change (e.g., `joystick`, `renderer`, `audio`, `app`, `adc`, `spi`, `board`).
- Step 3/6 (Select a gitmoji): Choose an appropriate icon based on your preference (e.g., :sparkles: for a new feature, :bug: for a bug fix); the usual mogi's meanings are marked below each option.
- Step 4/6 (Short description): Provide a brief, one-sentence summary of what you did (e.g., "Added interfaces for dynamic zero-point calibration and dead-zone filtering for the joystick"), then press Enter.
- Step 5/6 (Longer description): Provide a list(use `-` at the sentence head) to give a detailed explanation or if this change involves multiple aspects (for example, modifying both code and documentation). Use `\n` to make a line break before each sentence head `-`.
- Step 6/6 (Breaking changes): Always press Enter to skip.

Review the generated title in the Source Control message box. Check the format and content here.

```text
feat(joystick): ✨ add startup calibration and dead zone

- average the startup samples for each axis
- return one fire event per debounced press
- update the controller test cases
```

Click **Commit**, then use **Git: Push**. For a new branch, select **Publish Branch**.

A commit saves a local checkpoint. Push uploads it to GitHub.

### Step 6. Open a pull request

After pushing the branch:

1. On GitHub, select **Compare & pull request**, or open **Pull requests → New pull request**.
2. Set the base branch to `main`.
3. Set the compare branch to your feature branch.
4. Review the changed files.
5. Fill in the description and create the PR.
6. Ask another team member to review it.

You can also run **GitHub Pull Requests: Create Pull Request** in VS Code.

Use this PR description format.

```markdown
## Changes

- Describe the behavior added or fixed.

## Validation

- Build result
- Relevant test IDs and results
- Hardware tests still needed

## Shared changes

- Public interfaces, pins, timers, or project settings changed
- Write "None" if there are no shared changes
```

If the branch has conflicts with `main`, update the feature branch, resolve the conflicts, and repeat the affected tests before merging.

### Step 7. Merge and clean up

After review and the required checks:

1. Merge the PR using the team's agreed merge method.
2. Delete the remote feature branch after it has been merged and no one needs it for further work.
3. Switch your local checkout to `main`.
4. Pull the merged code.
5. Delete the finished local branch.

```powershell
git switch main
git pull --ff-only origin main
git branch -d feature/joystick-calibration
git fetch --prune
```

Replace the example branch name with your own.

A normal merge commit preserves the branch's commits in `main`. With squash or rebase merging, `git branch -d` may report that the branch is not merged. Check the PR and local work before deleting it another way.

Start the next task from the updated `main`.

## Commit message reference

Use the format `type(scope): short description`. Emoji is optional.

### Types

| Type | Use |
| --- | --- |
| `feat` | Add a feature, driver operation, or game behavior |
| `fix` | Correct a bug |
| `docs` | Change documentation |
| `test` | Add or update executable tests or test fixtures |
| `refactor` | Reorganize code while preserving behavior |
| `chore` | Change project settings, ignore rules, or development configuration |

### Scopes

| Scope | Files or behavior |
| --- | --- |
| `app` | `code/app/` |
| `joystick` | `code/joystick/` |
| `renderer` | Game drawing and layout in `code/display/renderer.*` |
| `display` | ST7796 operations and graphics assets |
| `audio` | `code/audio/` |
| `adc` | `code/drivers/adc.*` |
| `spi` | `code/drivers/spi.*` |
| `board` | Pins, clock, PPS, configuration bits, and shared time base |
| `docs` | README and `docs/` |
| `project` | Shared MPLAB X project configuration |

Choose the type and scope based on the main purpose of the change.

For example, a new joystick feature and its documentation can be one `feat(joystick)` commit. Unrelated changes should be staged and committed separately.

If a public interface changes, update its callers and document the change in the PR. Use a breaking-change marker when an existing caller must change.

## View history with Git Graph

Run **Git Graph: View Git Graph** from the Command Palette.

- Select a commit to see its changed files.
- Select a file to compare its contents.
- Use the branch labels to find `main` and published feature branches.
- Fetch before checking remote progress.

Git Graph shows committed work that your checkout has received. A teammate's uncommitted or unpushed work will not appear.

## Resolve a conflict

1. Commit or stash your current work before updating the branch.
2. Stay on the feature branch and fetch the latest remote commits.
3. Merge `origin/main` into the feature branch.
4. Review each conflicting file with the affected module contributor.
5. Stage the resolved files and complete the merge commit.
6. Rebuild, repeat the affected tests, and push the feature branch.

For MPLAB project XML conflicts, check that every needed source file and shared setting remains present. Open the project again and verify the logical folders.

## Update the Wiki

Open the page on GitHub and select **Edit**. Update the content, check **Preview**, and enter a short edit message such as `Update branch workflow`. Select **Save page** to publish the change.

## References

- [VS Code repositories and remotes](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
- [GitHub pull requests in VS Code](https://code.visualstudio.com/docs/sourcecontrol/github)
- [Editing GitHub Wiki pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
