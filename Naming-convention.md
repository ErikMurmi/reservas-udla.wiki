# Branch Naming Convention

For this project, we adopt a branch naming convention that ensures all work is understandable for everyone. Each branch follows the format `<branch-type>/<description-ticketid>`.

## Branch Types

### Feature

Branches of this type are used to develop new features for the project. When starting work on a new feature, create a branch with this type followed by a brief description of the feature and its corresponding ticket ID.

Example: `feature/add-user-authentication-123`

### BugFix

BugFix branches are utilized to address and resolve bugs or issues in the codebase. When fixing a bug, create a branch with this type followed by a brief description of the bug and its corresponding ticket ID.

Example: `bugfix/fix-null-pointer-error-456`

### HotFix

HotFix branches are for addressing critical issues or bugs that require immediate attention and cannot wait for the next regular release cycle. When working on a hotfix, create a branch with this type followed by a brief description of the hotfix and its corresponding ticket ID.

Example: `hotfix/resolve-security-vulnerability-789`

### Release

Release branches are created when preparing for a new version release. These branches undergo testing, bug fixing, and other necessary tasks to ensure the release is stable. The release type is used followed by a brief description of the release version.

Example: `release/1.2.0`

---

For more information about the Gitflow workflow, you can refer to the following link: [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
