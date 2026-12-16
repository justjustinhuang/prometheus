# EDIM Git Branching Strategy

## 1. Purpose

This document defines the Git branching strategy for the EDIM repository.

The objective is to establish a consistent, controlled process for developing, reviewing, and merging changes to SQL scripts, Azure Data Factory (ADF) assets, and project documentation.

This strategy emphasizes simplicity, traceability, collaboration, and code quality.

---

## 2. Branching Model

The repository follows a simplified feature-branch workflow.

The `main` branch serves as the primary, stable branch containing reviewed and approved changes.

All development work should occur in separate, temporary branches before being merged into `main` through Pull Requests (PRs).

### Branch Types

| Branch Type | Naming Convention | Purpose | Lifecycle |
|-------------|-------------------|---------|-----------|
| Main | `main` | Official, approved repository content | Permanent |
| Feature | `feature/<description>` | New SQL scripts, ADF pipelines, or functionality | Temporary |
| Fix | `fix/<description>` | Corrections to existing scripts or configurations | Temporary |
| Documentation | `docs/<description>` | Documentation additions or updates | Temporary |
| Maintenance | `chore/<description>` | Repository configuration and maintenance | Temporary |

### Examples

- `feature/add-customer-extract`
- `feature/adf-inventory-pipeline`
- `fix/correct-sql-join`
- `docs/update-git-runbook`
- `chore/update-codeowners`

Branch names should be lowercase, descriptive, and use hyphens to separate words.

---

## 3. Main Branch Governance

The `main` branch represents the approved state of the repository.

The following protections are recommended:

1. Changes to `main` must be submitted through Pull Requests.
2. At least one approval is required before merging.
3. Code Owner approval is required for files governed by CODEOWNERS.
4. All review conversations must be resolved before merging.
5. Direct pushes to `main` should be restricted.
6. Force pushes and branch deletion should be prohibited.
7. Required automated checks must pass before merging, where configured.

These protections must be configured through GitHub repository settings.

The CODEOWNERS file identifies designated reviewers but does not independently enforce mandatory approvals.

---

## 4. Standard Development Workflow

All contributors should follow the workflow below.

### Step 1: Update the Local Main Branch

Before beginning new work, ensure the local repository is current.

```bash
git switch main
git pull origin main
```

### Step 2: Create a Working Branch

Create a new branch from the updated `main` branch.

Example:

```bash
git switch -c feature/add-customer-extract
```

All changes should be made within this branch rather than directly on `main`.

### Step 3: Make Changes

Modify or add files within the appropriate repository directories.

Examples:

- `/sql/` - SQL scripts and related database objects
- `/adf/` - Azure Data Factory pipelines and associated assets
- `/docs/` - Technical documentation and runbooks
- `/.github/` - GitHub configuration files

Contributors should ensure changes are appropriately documented and tested.

### Step 4: Commit Changes

Stage and commit the relevant files.

```bash
git add .
git commit -m "Add customer extraction SQL script"
```

Commit messages should be concise and clearly describe the change.

Avoid generic messages such as:

- `updates`
- `changes`
- `fix stuff`

### Step 5: Push the Branch to GitHub

Push the working branch to the remote repository.

```bash
git push -u origin feature/add-customer-extract
```

The branch will become available in GitHub.

### Step 6: Open a Pull Request

In GitHub:

1. Navigate to the repository.
2. Open a Pull Request from the working branch into `main`.
3. Complete the Pull Request template.
4. Provide a description of the changes.
5. Document testing and validation performed.
6. Request review from the appropriate reviewers.

GitHub may automatically request reviewers based on the CODEOWNERS configuration.

### Step 7: Review and Approval

Reviewers should verify:

- Changes are appropriate and understandable.
- SQL or ADF changes have been validated.
- No credentials or sensitive information are included.
- Documentation is updated where necessary.
- Changes follow repository conventions.

Any requested corrections should be committed to the same working branch.

The Pull Request should not be merged until all required approvals and checks have been satisfied.

### Step 8: Merge the Pull Request

Once approved, the Pull Request may be merged into `main`.

**Squash and merge** is the preferred merge method for this repository.

This combines the commits from the working branch into a single commit on `main`, keeping the main branch history concise.

### Step 9: Delete the Working Branch

After merging, delete the temporary branch from GitHub.

The local branch may also be deleted.

```bash
git switch main
git pull origin main
git branch -d feature/add-customer-extract
```

Temporary branches should not be retained indefinitely after successful merges.

---

## 5. Pull Request Standards

Every Pull Request should include:

1. A descriptive title.
2. A summary of the changes.
3. The reason for the changes.
4. Testing or validation performed.
5. Relevant dependencies.
6. Deployment considerations, if applicable.

The repository's standard PR template is located at:

`.github/PULL_REQUEST_TEMPLATE.md`

### Recommended PR Size

Pull Requests should be focused on a specific change or related group of changes.

Avoid combining unrelated SQL, ADF, and documentation modifications into a single PR unless necessary.

Smaller PRs are generally easier to review, validate, and troubleshoot.

---

## 6. Code Ownership and Review

The repository uses GitHub CODEOWNERS to identify responsible reviewers.

Configuration file:

`.github/CODEOWNERS`

Ownership may be assigned by directory.

Examples:

- SQL scripts: Designated SQL reviewers
- ADF assets: Designated ADF reviewers
- Documentation: Designated documentation reviewers
- Repository configuration: Designated repository maintainers

Multiple individuals or GitHub teams may be assigned ownership of a directory.

Where Code Owner approval is required, approval from one eligible Code Owner generally satisfies the Code Owner requirement.

Additional approvals may be required depending on repository protection settings.

---

## 7. SQL and ADF Considerations

### SQL Changes

SQL changes should be reviewed for:

- Syntax correctness
- Query logic and expected results
- Performance considerations
- Dependencies on database objects
- Potential impact on downstream processes

Where practical, SQL scripts should be tested in an appropriate non-production environment before merging.

### Azure Data Factory Changes

ADF changes should be reviewed for:

- Pipeline configuration
- Dataset and linked service references
- Parameterization
- Environment-specific settings
- Pipeline dependencies
- Validation and execution results

Credentials, secrets, and environment-specific sensitive information must not be committed to the repository.

### Important Deployment Distinction

Merging changes into `main` does not automatically mean those changes have been deployed to a production database or Azure Data Factory environment.

Deployment and release processes must be managed separately unless an approved automated deployment pipeline has been configured.

---

## 8. Handling Urgent Fixes

Urgent corrections should follow the standard PR workflow whenever possible.

Recommended branch naming:

`fix/<description>`

Example:

`fix/correct-inventory-filter`

For urgent production issues:

1. Create a fix branch from `main`.
2. Implement the smallest necessary correction.
3. Perform appropriate validation.
4. Open a Pull Request.
5. Obtain required approval.
6. Merge the correction into `main`.
7. Follow the established deployment process.

Any exceptions to normal review requirements should require explicit authorization from the repository maintainers.

---

## 9. Branch Cleanup

Temporary branches should be deleted after their Pull Requests are successfully merged.

Contributors should avoid:

- Creating unnecessary permanent branches.
- Reusing previously merged feature branches.
- Maintaining long-running branches without synchronization.
- Committing directly to `main`.

Keeping branches short-lived reduces merge conflicts and simplifies collaboration.

---

## 10. Responsibilities

### Contributors

- Create appropriately named working branches.
- Follow repository standards.
- Test changes before requesting review.
- Provide clear PR descriptions.
- Address reviewer feedback.

### Code Owners

- Review changes affecting their assigned directories.
- Validate technical correctness.
- Identify potential risks or dependencies.
- Approve changes when appropriate.

### Repository Maintainers

- Manage repository settings and permissions.
- Maintain branch protection rules.
- Maintain CODEOWNERS and PR templates.
- Monitor adherence to the branching strategy.
- Coordinate exceptions when necessary.

---

## 11. Initial Workflow Validation

After the repository is configured, an initial test Pull Request should be completed.

### Test Procedure

1. Confirm the `main` branch exists.
2. Confirm the PR template is available.
3. Confirm CODEOWNERS is configured.
4. Confirm branch protection rules are enabled.
5. Create a temporary branch named `feature/test-pr-workflow`.
6. Make a small documentation change.
7. Commit and push the change.
8. Open a Pull Request targeting `main`.
9. Verify the PR template appears.
10. Verify appropriate Code Owners are requested.
11. Obtain the required approval.
12. Merge the Pull Request.
13. Verify the change appears in `main`.
14. Delete the temporary branch.

Successful completion demonstrates that the repository's basic branching, review, and merge workflow is operational.

---

## 12. Future Considerations

The branching strategy may be expanded as the repository and development processes mature.

Potential future enhancements include:

- Automated SQL validation
- Automated ADF validation
- GitHub Actions workflows
- Integration with Azure DevOps work items
- Release tagging and versioning
- Automated deployment pipelines
- Additional environment-specific release controls

These enhancements are not required for the initial repository setup.

---

## 13. Summary

The EDIM repository uses a simplified feature-branch workflow centered on `main`.

Key principles:

1. `main` contains reviewed and approved changes.
2. Development occurs in temporary working branches.
3. Changes are submitted through Pull Requests.
4. Required reviewers approve changes before merging.
5. Squash merging is preferred.
6. Temporary branches are deleted after merging.
7. Production deployment is managed separately from Git merging.

This approach provides a consistent and manageable foundation for EDIM repository development.
