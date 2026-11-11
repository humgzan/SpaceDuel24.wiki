Follow these steps once on each computer. After setup, use [Team Workflow](https://github.com/humgzan/SpaceDuel24/wiki/Team-Workflow) for daily work.

## 1. Install Git and configure your identity

### Install Git for Windows

Download Git for your Windows architecture and run the installer.

[Git downloads](https://git-scm.com/downloads)

Use the following settings when the installer shows them. Keep the defaults for the other options.

| Installer option | Selection |
| --- | --- |
| Default editor | Visual Studio Code, if it is installed |
| Initial branch name | Override the default with `main` |
| PATH environment | Git from the command line and also from third-party software |
| Line ending conversions | Checkout Windows-style, commit Unix-style line endings |
| Credential helper | Git Credential Manager |

Restart VS Code after installation.

Open **Terminal → New Terminal** and check that Git is available.

```powershell
git --version
```

### Join the GitHub repository

1. Create a GitHub account if you do not have one.
2. Send your GitHub username to the repository administrator.
3. Accept the repository invitation.
4. Confirm that you can open the repository page.

[GitHub](https://github.com/)

### Choose your commit email

Use an email address that is added and verified in your GitHub account.

- A personal email is a good choice for long-term use.
- A university email also works if it is linked to your GitHub account.
- For privacy, copy your GitHub-provided `noreply` address from **Settings → Emails**.

Set your identity in the VS Code terminal. Replace the example email with your chosen address.

```bash
git config --global user.name "Your_Name"
git config --global user.email "your_verified_email@example.com"
```

Check the saved values.

```bash
git config --global --get user.name
git config --global --get user.email
```

If Git reports "Please tell me who you are", complete these settings and retry the commit.

The `--global` option applies this identity to all repositories on this computer.

## 2. Set up VS Code

VS Code includes Git support. The following extensions add the GUI features used by this team.

Open Extensions with `Ctrl+Shift+X` and search by extension ID.

| Extension | Extension ID | Use |
| --- | --- | --- |
| Conventional Commits | `vivaxy.vscode-conventional-commits` | Build a consistent commit message |
| Git Graph | `mhutchie.git-graph` | View branches, commits, and file changes |
| GitHub Pull Requests | `GitHub.vscode-pull-request-github` | Create and review pull requests |
| Better Git Line Blame | `mk12.better-git-line-blame` | View the commit associated with the current line |
| Markdown Preview Enhanced | `shd101wyy.markdown-preview-enhanced` | Preview Markdown documents |

You can also preview Markdown with VS Code's built-in preview using `Ctrl+Shift+V`.

### Configure Conventional Commits

We use the extension to prepare a message, then review and commit it ourselves.

Open Settings with `Ctrl+,`, search `Conventional Commits`, and change these values.

| Setting | Value |
| --- | --- |
| `conventionalCommits.autoCommit` | `false` |
| `conventionalCommits.lineBreak` | `\n` |

Use the project scopes listed in Team Workflow. Add more to the scope selections when needed.

The available prompts can vary with extension settings and version. Use the type, scope, optional emoji, and short description prompts to build the title.

**Here are the step-by-step instructions to commit:**

- Step 1/6 (Select the type): Select the type for this submission. For example, choose `feat` for a new feature, or `fix` for a bug fix. Choose docs when you only make a change to the docs directory.
- Step 2/6 (Select the scope): Select or enter the module name corresponding to this change (e.g., `joystick`, `renderer`, `audio`, `app`, `adc`, `spi`, `board`).
- Step 3/6 (Select a gitmoji): Choose an appropriate icon based on your preference (e.g., :sparkles: for a new feature, :bug: for a bug fix); the usual mogi's meanings are marked below each option.
- Step 4/6 (Short description): Provide a brief, one-sentence summary of what you did (e.g., "Added interfaces for dynamic zero-point calibration and dead-zone filtering for the joystick"), then press Enter.
- Step 5/6 (Longer description): Provide a list(use `-` at the sentence head) to give a detailed explanation or if this change involves multiple aspects (for example, modifying both code and documentation). Use `\n` to make a line break before each sentence head `-`.
- Step 6/6 (Breaking changes): Always press Enter to skip.
- Finally, use the top-left text container to check the format and content, then enter commit to publish/ update your branch to GitHub.

The repository currently defines module scopes in `.vscode/settings.json`. Check the settings above in VS Code, since the current workspace file only lists scopes.

## 3. Clone the project

1. On the GitHub repository page, select **Code → HTTPS** and copy the URL.
2. In VS Code, press `Ctrl+Shift+P`.
3. Run **Git: Clone**.
4. Paste the repository URL.
5. Select a parent directory, such as `D:\Projects\MPLABXProjects`.
6. Follow the browser sign-in prompt if one appears.
7. Open the cloned repository in VS Code.

Git creates the repository folder inside the directory you select.

## 4. Continue with MPLAB X

Use [Build and Program](https://github.com/humgzan/SpaceDuel24/wiki/Build-and-Program) to install the required compiler and open the project.

## References

- [Git downloads](https://git-scm.com/downloads)
- [Conventional Commits settings](https://marketplace.visualstudio.com/items?itemName=vivaxy.vscode-conventional-commits)
- [GitHub authentication](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)
