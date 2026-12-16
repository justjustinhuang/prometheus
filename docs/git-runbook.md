# EDIM Git Runbook

**Scope:** EDIM SQL scripts, Azure Data Factory (ADF) assets, and documentation  
**Audience:** EDIM contributors, reviewers, and repository maintainers  
**Companion policy:** [Branching Strategy](branching-strategy.md)

## 1. Purpose

This runbook explains **how to perform routine Git and GitHub operations** in the EDIM repository using VS Code and GitHub. For the rules governing branches, approvals, and ownership, consult `docs/branching-strategy.md`.

The examples assume:
- Git is installed and configured, and VS Code is open to the local repository folder.
- The GitHub repository has already been created and the local repository is connected to its remote, normally called `origin`.
- The primary branch is `main`.
- The contributor has permission to push a feature branch and create a pull request (PR).

Do not paste commands blindly: confirm your branch and changed files before committing.

## 2. Repository Layout

```text
repository-root/
├── .github/
│   ├── CODEOWNERS
│   └── PULL_REQUEST_TEMPLATE.md
├── sql/
├── adf/
├── docs/
│   ├── branching-strategy.md
│   └── git_runbook.md
├── .gitignore
└── README.md
```

Git does not track empty folders. Use a small `.gitkeep` placeholder if an empty folder must appear in GitHub.

## 3. First-Time Setup

### 3.1 Confirm Git and repository connection

Open **Terminal > New Terminal** in VS Code, from the repository root, and run:

```bash
git --version
git status
git remote -v
git branch --show-current
```

- `git status` confirms the working directory and whether files have changed.
- `git remote -v` shows the remote repository address. Do not assume the remote is correct without checking.
- `git branch --show-current` shows your active branch.

If your repository is not yet on your laptop, use GitHub's **Code > HTTPS** URL and clone it in VS Code (**Git: Clone**) or run:

```bash
git clone <repository-url>
```

Then open the cloned folder in VS Code. Replace `<repository-url>` with the actual URL. GitHub authentication may be requested.

### 3.2 Set your commit identity (if needed)

```bash
git config --global user.name "Your Name"
git config --global user.email "your-github-email@example.com"
```

Use the email address associated with your GitHub account or your GitHub-provided no-reply address, as appropriate for company policy.

## 4. Standard Change Workflow

### Step 1: Start from an up-to-date `main`

First save or commit any existing work. Then:

```bash
git switch main
git pull --ff-only origin main
```

`--ff-only` prevents Git from creating an unexpected merge commit during the pull. If it fails, stop and investigate rather than forcing it.

### Step 2: Create a temporary branch

Choose a descriptive name following the branching strategy:

```bash
git switch -c feature/add-customer-extract
```

Examples: `feature/adf-inventory-pipeline`, `fix/correct-sql-join`, `docs/update-runbook`, `chore/update-codeowners`.

**Do not create permanent branches named just `feature` or `docs`.** Create a new branch for each change.

### Step 3: Edit and inspect files

Use the VS Code Explorer to edit files in `sql/`, `adf/`, or `docs/`. Before staging:

```bash
git status
git diff
```

Check for unintended files, secrets, credentials, connection strings, or local environment configuration. `.gitignore` is a safety aid, not a secrets scanner.

### Step 4: Stage and commit

Prefer staging only the files relevant to your change:

```bash
git add sql/customer_extract.sql
git diff --cached
git commit -m "Add customer extraction SQL script"
```

For a documentation-only change, substitute the actual path, such as `docs/git_runbook.md`. You may stage individual files from VS Code's **Source Control** panel instead.

### Step 5: Push your branch

```bash
git push -u origin feature/add-customer-extract
```

Replace the example branch name with your own. This publishes the branch to GitHub and sets its upstream tracking branch.

### Step 6: Open a pull request

On the GitHub repository website:

1. Open **Pull requests > New pull request** (or select the branch's **Compare & pull request** prompt).
2. Set **base** to `main` and **compare** to your temporary branch.
3. Confirm the changed files and diff are correct.
4. Complete `.github/PULL_REQUEST_TEMPLATE.md` fields: purpose, change summary, testing, dependencies, and deployment considerations.
5. Create the PR, and request any reviewers not already requested automatically.

If CODEOWNERS is configured on the base branch, GitHub may request the designated owners. The file alone does not require their approval; repository rules must enforce that requirement.

### Step 7: Respond to review

- Read reviewer comments and make requested corrections on **the same branch**.
- Commit and push again; the existing PR updates automatically.
- Resolve conversations only after the concerns are addressed.
- Wait for the approvals and required checks configured for the repository.

### Step 8: Merge

Once required reviews and checks pass, use **Squash and merge** on GitHub if enabled. Confirm the final commit message. Do not bypass required protections.

**Merging is not deployment.** SQL changes are not automatically applied to a database, and ADF assets are not automatically deployed unless a separately configured release process performs those actions.

### Step 9: Clean up

Delete the remote feature branch using GitHub's **Delete branch** button after merging. Then in VS Code:

```bash
git switch main
git pull --ff-only origin main
git branch -d feature/add-customer-extract
```

If the local delete command warns that the branch is not fully merged, verify the PR was squash-merged and that your changes are present on `main`. Git may not recognize a squash merge as a direct merge; only then consider `git branch -D <branch-name>`, which force-deletes the local branch.

## 5. VS Code Alternative to Terminal Commands

Most daily actions are available in the VS Code UI:

1. **Branch:** Click the branch name in the status bar, or use Command Palette > **Git: Create Branch**.
2. **Edit:** Make changes in the Explorer/editor.
3. **Stage:** Open **Source Control** and click `+` next to the intended files.
4. **Commit:** Enter a descriptive message and select **Commit**.
5. **Push:** Select **Publish Branch** or **Push** in Source Control.
6. **PR:** Open GitHub in your browser and create the PR, or use an approved GitHub Pull Requests extension if installed.

The UI and terminal operate on the same Git repository. You can use either approach.

## 6. Review and Ownership

- `.github/CODEOWNERS` maps file paths to GitHub users or teams who should review them.
- A line such as `/sql/ @owner1 @owner2` lists multiple possible owners for SQL changes.
- When GitHub requires Code Owner review, **one eligible listed owner** can generally satisfy that requirement; additional total approval requirements may still apply.
- PR authors cannot approve their own PR to satisfy required review.
- Review requests and enforced approval requirements are different. Maintainers must configure protection or rulesets for `main`.

## 7. Validation Checklist Before a PR

### General

- [ ] Only intended files changed
- [ ] No passwords, tokens, keys, or sensitive data committed
- [ ] PR description explains the reason for the change
- [ ] Relevant documentation updated
- [ ] Any environment-specific assumptions identified

### SQL changes

- [ ] SQL syntax checked
- [ ] Query logic and expected results reviewed
- [ ] Dependencies and downstream effects considered
- [ ] Tested in an appropriate non-production environment when available

### ADF changes

- [ ] Pipeline JSON/configuration validated
- [ ] Linked services, datasets, and parameters checked
- [ ] Environment-specific values and secrets handled appropriately
- [ ] Pipeline tested in an approved environment when available

Document what was and was not tested in the PR. Do not claim execution testing if only static review was performed.

## 8. First Test PR: End-to-End Verification

Use a harmless documentation change rather than a production SQL or ADF change.

1. Confirm the PR template and CODEOWNERS are already committed to `main`.
2. Confirm `main` protection/ruleset settings are configured and applicable to the repository.
3. Update your local `main`:

   ```bash
   git switch main
   git pull --ff-only origin main
   git switch -c docs/test-pr-workflow
   ```

4. Make a small change to `README.md`, such as adding a one-line description of the repository.
5. Stage, commit, and push:

   ```bash
   git add README.md
   git commit -m "Test documentation PR workflow"
   git push -u origin docs/test-pr-workflow
   ```

6. Open a PR targeting `main`. Check that the template appears and the correct owner is requested for `README.md` (if assigned in CODEOWNERS).
7. Obtain review from another eligible person, confirm required checks and protections, then **Squash and merge**.
8. Verify the README change appears on `main` on GitHub.
9. Delete the remote branch and update your local `main`.
10. Record the PR link, reviewer, merge result, and any settings that did not behave as expected.

**Success criteria:** template displayed; ownership request matched the configuration; protections were enforced; authorized approval was obtained; merge succeeded; content appeared on `main`.

## 9. Common Problems and Safe Responses

| Symptom | Likely cause | What to do |
|---|---|---|
| `fatal: not a git repository` | Terminal is in the wrong folder | Open the cloned repository root in VS Code; run `git status`. |
| `Author identity unknown` | Name/email not configured | Set `git config user.name` and `user.email`. |
| `nothing to commit` | No tracked changes are staged | Run `git status`; check whether files are ignored or unchanged. |
| `rejected (non-fast-forward)` on push | Remote branch has changes you lack | Fetch and inspect the changes; coordinate before integrating. Never force-push shared branches casually. |
| Merge conflict | Two branches edited overlapping lines | Review conflict markers in VS Code, choose the correct content, test, then complete the merge/rebase carefully. |
| PR template not shown | File absent from default branch or incorrectly named | Confirm `.github/PULL_REQUEST_TEMPLATE.md` is committed to `main`. |
| CODEOWNER not requested | Path rule, owner permissions, or base-branch file issue | Check `.github/CODEOWNERS` on `main`, exact paths, and owner access. |
| Merge button disabled | Missing approvals, unresolved conversations, or failed checks | Read GitHub's merge requirements and address the listed blockers. |
| Changes visible locally but not on GitHub | Changes not committed/pushed, or wrong branch selected | Check `git status`, `git branch --show-current`, and the branch selector on GitHub. |

If unsure about a conflict or rejected push, stop and ask a repository maintainer before using destructive commands such as `reset --hard` or `push --force`.

## 10. Maintainer Setup and Periodic Checks

Repository maintainers should:

1. Ensure `main` is the default branch.
2. Commit `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`, and `.gitignore`.
3. Configure a GitHub ruleset or branch protection rule targeting `main`.
4. Require PRs, at least one approval, and Code Owner review as adopted in the branching strategy.
5. Require conversation resolution and restrict force pushes/deletion.
6. Configure required automated checks **only when such checks actually exist**.
7. Verify relevant users/teams have appropriate access and reviewers can approve.
8. Confirm the repository's chosen merge method, preferably **Squash and merge**.
9. Run the first test PR and periodically verify settings remain effective.

GitHub organization policies, repository permissions, and plan features may affect available controls. The documented standards are not automatically enforced until the relevant settings are enabled.

## 11. Quick Reference

| Goal | Command |
|---|---|
| Show status | `git status` |
| Show current branch | `git branch --show-current` |
| Update main | `git switch main` then `git pull --ff-only origin main` |
| Create branch | `git switch -c feature/my-change` |
| Inspect unstaged changes | `git diff` |
| Stage a file | `git add path/to/file` |
| Inspect staged changes | `git diff --cached` |
| Commit | `git commit -m "Describe change"` |
| Push new branch | `git push -u origin feature/my-change` |
| Delete merged local branch | `git branch -d feature/my-change` |

## 12. Related Files

- `docs/branching-strategy.md`: branching rules, governance, and standards
- `.github/PULL_REQUEST_TEMPLATE.md`: PR submission checklist
- `.github/CODEOWNERS`: ownership mapping
- `.gitignore`: local files and patterns excluded from new Git tracking
- `README.md`: repository introduction

**Maintenance note:** Update this runbook whenever the team's approved workflow, branch protections, or deployment process changes.
