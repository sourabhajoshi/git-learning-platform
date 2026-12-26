# Git & GitHub – Complete Developer Reference

A practical reference guide covering Git fundamentals, daily Git commands, important Git features, GitHub collaboration, CI/CD basics, and real-time developer workflows.

---

# Table of Contents

## Section 1 – Git Fundamentals
- [01. Introduction to Git](#01-introduction-to-git)
- [02. Git Architecture](#02-git-architecture)
- [03. Git HEAD & References](#03-git-head--references)
- [04. Installation & Configuration](#04-installation--configuration)

## Section 2 – Daily Git Commands
- [05. Repository Management](#05-repository-management)
- [06. Staging & Committing](#06-staging--committing)
- [07. Git History & Inspection](#07-git-history--inspection)
- [08. Branching](#08-branching)
- [09. Merging & Conflicts](#09-merging--conflicts)
- [10. Remote Repository](#10-remote-repository)
- [11. Push, Pull & Fetch](#11-push-pull--fetch)
- [12. Undo & Reset](#12-undo--reset)
- [13. Stash & Recovery](#13-stash--recovery)
- [14. Rebase & Cherry-pick](#14-rebase--cherry-pick)

## Section 3 – Important Git Features
- [15. Tags & Commit Management](#15-tags--commit-management)
- [16. Git Configuration & File Management](#16-git-configuration--file-management)

## Section 4 – GitHub & Collaboration
- [17. GitHub Fundamentals](#17-github-fundamentals)
- [18. Fork & Pull Request](#18-fork--pull-request)
- [19. Team Collaboration & CI/CD](#19-team-collaboration--cicd)

## Section 5 – Practical Developer Reference
- [20. Real-Time Workflow & Troubleshooting](#20-real-time-workflow--troubleshooting)

---

# Section 1 – Git Fundamentals

## 01. Introduction to Git

### What is Git?

Git is a **Distributed Version Control System (DVCS)** used to track changes in source code and files.

It helps developers:
- Track code changes.
- Maintain different versions of a project.
- Work on features independently.
- Collaborate with other developers.
- Recover previous versions of code.
- Understand who changed a file and when.

### Why do we need Git?

Imagine you are developing a Django application.

You have a working version of your application. You add a new feature, but the feature introduces errors.

Without Git, you may need to manually recover the previous code.

With Git, you can:
- View previous changes.
- Compare versions.
- Restore previous code.
- Create separate branches for new features.

### What is Version Control?

Version Control is a system that records changes made to files over time.

Example:

```text
Version 1 → Login feature added
Version 2 → Registration feature added
Version 3 → Password reset added
Version 4 → Bug fixed
```

You can inspect or recover previous versions.

### Types of Version Control Systems

#### 1. Local Version Control System

Changes are tracked on one computer.

```text
Developer Computer
       |
       v
 Local Version History
```

Limitation: Collaboration and sharing are difficult.

#### 2. Centralized Version Control System (CVCS)

A central server stores the project history.

Examples: SVN, CVS.

```text
       Central Server
        /     |     \
       /      |      \
 Developer  Developer Developer
    A          B        C
```

Limitation: Developers depend heavily on the central server.

#### 3. Distributed Version Control System (DVCS)

Every developer has a local copy of the repository and its history.

Example: Git.

```text
        Remote Repository
          /     |     \
         /      |      \
      Dev A   Dev B   Dev C
       Local   Local   Local
       Repo    Repo    Repo
```

Benefits:
- Work offline.
- Maintain local history.
- Create branches easily.
- Collaborate with other developers.

### Git vs GitHub

| Git | GitHub |
|---|---|
| Version control system | Cloud-based development platform |
| Installed on a computer | Accessed through a website or tools |
| Tracks code changes | Hosts Git repositories |
| Works locally | Supports online collaboration |
| Uses Git commands | Provides PRs, Issues, Actions, etc. |

**Simple example:**

Git is the tool used to track your code changes.

GitHub is a platform where you can store and collaborate on Git repositories.

Other Git hosting platforms include GitLab and Bitbucket.

### Benefits of Git

1. Tracks every commit.
2. Supports multiple branches.
3. Allows developers to work independently.
4. Makes collaboration easier.
5. Helps recover lost or changed work.
6. Supports code reviews.
7. Integrates with CI/CD pipelines.

---

## 02. Git Architecture

Git uses different areas to manage code changes.

### Main Components

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

### 1. Working Directory

The Working Directory is the folder where you create, edit, and delete project files.

Example:

```text
todo-management/
    manage.py
    requirements.txt
    users/
    tasks/
```

When you modify `views.py`, the change first exists in your Working Directory.

### 2. Staging Area

The Staging Area is where you select changes that should be included in the next commit.

Command:

```bash
git add views.py
```

This stages the changes in `views.py`.

Think of staging as preparing files before saving a version.

### 3. Local Repository

The Local Repository stores committed project history on your computer.

Command:

```bash
git commit -m "Add task API"
```

Git records the staged changes as a commit.

### 4. Remote Repository

The Remote Repository is another copy of the repository, usually hosted on GitHub, GitLab, or Bitbucket.

Command:

```bash
git push origin main
```

This sends your local commits to the remote repository.

### Git Workflow

```text
      Working Directory
              |
              | git add
              v
        Staging Area
              |
              | git commit
              v
       Local Repository
              |
              | git push
              v
       Remote Repository
```

### How to check file status

```bash
git status
```

Git shows:
- Modified files.
- Untracked files.
- Staged files.
- Current branch.
- Whether local and remote branches are synchronized.

### What is a Snapshot?

Git stores project states through commits.

A commit represents a recorded state of the repository.

Git uses content-based objects and efficient storage rather than simply saving a complete independent copy of every file for every commit.

### What is a Commit?

A commit is a recorded change in Git history.

Example:

```bash
git add .
git commit -m "Add user registration API"
```

A commit includes:
- Commit ID.
- Author information.
- Date.
- Commit message.
- References to its parent commit or commits.
- Project tree representing the committed state.

### Basic Git Areas Summary

| Area | Purpose |
|---|---|
| Working Directory | Edit files |
| Staging Area | Prepare changes |
| Local Repository | Store commits |
| Remote Repository | Share commits |

---

## 03. Git HEAD & References

### What is HEAD?

HEAD is a reference that tells Git which commit or branch position is currently checked out.

Normally, HEAD points to the current branch.

Example:

```text
main
 |
 v
Commit C3  ← HEAD
 |
Commit C2
 |
Commit C1
```

When you make a new commit on `main`, the branch reference moves to the new commit, and HEAD follows it.

### HEAD vs Branch

| HEAD | Branch |
|---|---|
| Identifies the current checkout position | Identifies a branch tip |
| Usually points to a branch | Points to a commit |
| Can point directly to a commit | Moves as commits are added |

### Check current HEAD

```bash
git log -1
```

Displays the latest commit reachable from the current checkout.

```bash
git show HEAD
```

Displays details of the commit referenced by HEAD.

### What is HEAD~1?

`HEAD~1` means the first parent of the current commit.

Example:

```text
C3 ← HEAD
 |
C2 ← HEAD~1
 |
C1 ← HEAD~2
```

Commands:

```bash
git show HEAD~1
git show HEAD~2
```

### What is HEAD^?

`HEAD^` means the first parent of HEAD.

For a normal commit with one parent:

```text
HEAD^ = HEAD~1
```

For merge commits, parent references can be specified:

```bash
git show HEAD^1
git show HEAD^2
```

- `HEAD^1`: First parent.
- `HEAD^2`: Second parent.

### What is Detached HEAD?

Normally, HEAD points to a branch.

In detached HEAD state, HEAD points directly to a commit instead of a branch.

Example:

```bash
git checkout a1b2c3d
```

Now you are viewing a specific commit, not working on a branch tip.

You can inspect or test old code in this state.

If you create commits in detached HEAD state, they are not automatically attached to a branch. Create a branch to keep them reachable:

```bash
git switch -c recovery-branch
```

### How to move HEAD

Switch to a branch:

```bash
git switch main
```

Move to a previous commit for inspection:

```bash
git checkout HEAD~1
```

Return to a branch:

```bash
git switch main
```

### Important Note

Do not confuse moving HEAD with deleting commits.

Commands such as `git reset` can move the current branch reference and change the working or staging state. Understand the reset mode before using it.

---

## 04. Installation & Configuration

### Install Git

Download Git:

https://git-scm.com/downloads

Install the version suitable for your operating system.

### Check Git Version

```bash
git --version
```

Example output:

```text
git version 2.x.x
```

### Configure Username

```bash
git config --global user.name "Your Name"
```

This configures the author name used for new commits.

### Configure Email

```bash
git config --global user.email "you@example.com"
```

Use an email associated with your GitHub account if you want GitHub to associate your commits with that account.

### Global vs Local Configuration

| Configuration | Scope |
|---|---|
| System | All users on the system |
| Global | Current operating-system user |
| Local | Current repository |

Global configuration:

```bash
git config --global user.name "Developer"
```

Local configuration:

```bash
git config --local user.name "Project Developer"
```

Local configuration overrides the global value for that repository.

### Set Default Branch Name

```bash
git config --global init.defaultBranch main
```

New repositories initialized with Git will use `main` as their default branch.

### View Configuration

```bash
git config --list
```

View username:

```bash
git config user.name
```

View email:

```bash
git config user.email
```

View where configuration comes from:

```bash
git config --list --show-origin
```

### Git Configuration File Locations

```text
System  → Installation-level configuration
Global  → ~/.gitconfig
Local   → .git/config
```

### Useful Configuration

```bash
git config --global core.editor "code --wait"
```

Sets Visual Studio Code as the Git editor if the `code` command is available.

```bash
git config --global pull.rebase false
```

Configures pull to use merge rather than rebase by default.

---

# Section 2 – Daily Git Commands

## 05. Repository Management

### What is a Repository?

A repository is a project directory tracked by Git, including its version history.

Example:

```text
todo-management/
    .git/
    manage.py
    requirements.txt
    README.md
    users/
    tasks/
```

### What is the `.git` Folder?

The `.git` folder contains Git's internal repository data.

It stores information such as:
- Commits.
- Branch references.
- Configuration.
- Tags.
- Objects.
- Repository metadata.

**Important:** Do not manually edit or delete the `.git` folder unless you intentionally want to remove the repository's Git metadata.

### 1. Initialize a Repository

```bash
git init
```

Creates a new Git repository in the current directory.

Example:

```bash
mkdir todo-management
cd todo-management
git init
```

### 2. Clone a Repository

```bash
git clone https://github.com/username/project.git
```

Downloads a remote repository to your computer.

Clone into a custom folder:

```bash
git clone https://github.com/username/project.git my-project
```

### 3. Check Repository Status

```bash
git status
```

Shows the current repository state.

### 4. Check Repository Root

```bash
git rev-parse --show-toplevel
```

Displays the root directory of the current Git repository.

### 5. Check Git Repository Information

```bash
git rev-parse --is-inside-work-tree
```

Returns whether the current directory is inside a Git working tree.

### 6. List Files

```bash
git ls-files
```

Displays files tracked by Git.

### `git init` vs `git clone`

| git init | git clone |
|---|---|
| Creates a new local repository | Copies an existing repository |
| Does not download remote history | Downloads repository history |
| Used for new projects | Used for existing projects |

---

## 06. Staging & Committing

### What is Staging?

Staging means selecting changes that should be included in the next commit.

### What is Committing?

Committing means recording staged changes in Git history.

### 1. Add a Specific File

```bash
git add views.py
```

Stages changes in `views.py`.

### 2. Add Multiple Files

```bash
git add views.py models.py
```

Stages both files.

### 3. Add All Changes

```bash
git add .
```

Stages new and modified files under the current directory, including applicable deletions.

```bash
git add -A
```

Stages additions, modifications, and deletions throughout the working tree.

### 4. Commit Changes

```bash
git commit -m "Add user login API"
```

Creates a commit using staged changes.

### 5. View Unstaged Changes

```bash
git diff
```

Shows differences between the Working Directory and Staging Area.

### 6. View Staged Changes

```bash
git diff --staged
```

Shows changes staged for the next commit compared with HEAD.

### 7. Commit Workflow

```text
Modify Files
     |
     v
  git status
     |
     v
   git add
     |
     v
 git diff --staged
     |
     v
 git commit
```

### Good Commit Messages

Good examples:

```bash
git commit -m "Add user authentication API"
git commit -m "Fix task creation validation"
git commit -m "Update database configuration"
```

Avoid unclear messages:

```bash
git commit -m "Changes"
git commit -m "Update"
git commit -m "Final"
```

### Partial Staging

```bash
git add -p
```

Allows you to interactively select individual changes or chunks from a file.

Useful when a file contains multiple unrelated changes.

---

## 07. Git History & Inspection

Git provides commands to inspect previous commits and understand code changes.

### 1. View Commit History

```bash
git log
```

Displays commit history for the current branch.

### 2. Compact History

```bash
git log --oneline
```

Displays each commit in a compact format.

### 3. View Recent Commits

```bash
git log -5
```

Displays the five latest commits.

### 4. View Branch Graph

```bash
git log --oneline --graph --all
```

Displays a graphical representation of commit history across references.

### 5. View a Specific Commit

```bash
git show <commit-id>
```

Displays commit information and its changes.

Example:

```bash
git show a1b2c3d
```

### 6. View File Changes

```bash
git diff
```

Shows unstaged changes.

```bash
git diff --staged
```

Shows staged changes.

Compare two commits:

```bash
git diff commit1 commit2
```

### 7. Find Who Changed a Line

```bash
git blame views.py
```

Shows the commit and author information associated with lines in a file.

For a specific range:

```bash
git blame -L 10,30 views.py
```

### 8. Search Commit Messages

```bash
git log --grep="login"
```

Searches commit messages containing `login`.

### 9. View History of a File

```bash
git log -- views.py
```

Displays commits affecting `views.py`.

### 10. View Commit ID

```bash
git rev-parse HEAD
```

Displays the full commit ID referenced by HEAD.

### Useful History Commands

| Command | Purpose |
|---|---|
| `git log` | View history |
| `git log --oneline` | Compact history |
| `git show` | Inspect a commit |
| `git diff` | Compare changes |
| `git blame` | Identify line history |
| `git log --graph` | View commit graph |
| `git rev-parse HEAD` | Get current commit ID |

---

## 08. Branching

### What is a Branch?

A branch is a movable reference to a commit.

It allows developers to work on different features independently without directly changing the main development line.

Example:

```text
             feature-login
                  |
                  v
main: C1 → C2 → C3
                  |
                  v
             feature-api
```

### Why Do We Need Branches?

Imagine three developers working on one project:

- Developer A: Login API.
- Developer B: Registration API.
- Developer C: Payment API.

Each developer can work on a separate branch.

### 1. List Branches

```bash
git branch
```

Lists local branches.

```bash
git branch -a
```

Lists local and remote-tracking branches.

### 2. Create a Branch

```bash
git branch feature-login
```

Creates a branch without switching to it.

### 3. Switch Branch

```bash
git switch feature-login
```

Switches to an existing branch.

### 4. Create and Switch

```bash
git switch -c feature-login
```

Creates a branch and switches to it.

### 5. Delete a Branch

```bash
git branch -d feature-login
```

Deletes a branch if Git considers it safely merged.

Force delete:

```bash
git branch -D feature-login
```

Deletes the branch even if it has unmerged changes.

### 6. Rename a Branch

```bash
git branch -m old-name new-name
```

Renames a local branch.

### 7. View Current Branch

```bash
git branch --show-current
```

Displays the current branch name.

### Recommended Branch Naming

```text
feature/user-login
feature/payment-api
bugfix/login-error
hotfix/security-patch
release/v1.0.0
```

### Example Developer Workflow

```bash
git switch main
git pull origin main

git switch -c feature/user-login

# Make code changes

git add .
git commit -m "Add user login API"

git push -u origin feature/user-login
```

The branch can then be used to create a Pull Request on GitHub.

---

## 09. Merging & Conflicts

### What is Merging?

Merging combines changes from one branch into another branch.

Example:

```text
Before Merge:

main:    C1 → C2 → C3
                    \
feature:             F1 → F2

After Merge:

main:    C1 → C2 → C3 → M1
                    \     /
feature:             F1 → F2
```

### 1. Merge a Branch

First switch to the target branch:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature-login
```

This integrates the changes from `feature-login` into `main`.

### 2. Fast-Forward Merge

A fast-forward merge happens when the target branch has not moved forward since the feature branch was created.

Git simply moves the target branch reference forward.

```text
Before:

main:    C1 → C2
              \
feature:       F1 → F2

After:

main:    C1 → C2 → F1 → F2
```

No merge commit is required.

### 3. Three-Way Merge

A three-way merge uses:
- Common ancestor.
- Current branch tip.
- Incoming branch tip.

Git combines changes and normally creates a merge commit when necessary.

### 4. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes.

Example:

Both developers modify the same lines of a file.

Git may display:

```text
<<<<<<< HEAD
print("Hello Developer")
=======
print("Hello Team")
>>>>>>> feature-login
```

Meaning:

- `<<<<<<< HEAD`: Current branch changes.
- `=======`: Separates the two versions.
- `>>>>>>> feature-login`: Incoming branch changes.

### 5. Resolve Merge Conflict

Step 1: Open the conflicting file.

Step 2: Decide which changes should remain.

Step 3: Remove conflict markers.

Example resolved code:

```python
print("Hello Team")
```

Step 4: Stage the resolved file.

```bash
git add views.py
```

Step 5: Complete the merge.

```bash
git commit
```

### 6. Abort Merge

If you want to cancel an in-progress merge:

```bash
git merge --abort
```

Returns the working tree to the state before the merge attempt, where possible.

### Merge Workflow

```bash
git switch main
git pull origin main

git merge feature-login

# Resolve conflicts if required

git add .
git commit
```

---

## 10. Remote Repository

### What is a Remote Repository?

A remote repository is a Git repository hosted somewhere other than your local machine.

Examples:
- GitHub.
- GitLab.
- Bitbucket.

### What is a Remote?

A remote is a named reference to another repository.

Example:

```text
Local Repository
       |
       | origin
       v
GitHub Repository
```

### 1. View Remotes

```bash
git remote
```

Displays configured remote names.

### 2. View Remote URLs

```bash
git remote -v
```

Displays remote names and their fetch/push URLs.

### 3. Add a Remote

```bash
git remote add origin https://github.com/user/project.git
```

Adds a remote named `origin`.

### 4. Change Remote URL

```bash
git remote set-url origin https://github.com/user/new-project.git
```

Changes the URL of an existing remote.

### 5. Remove a Remote

```bash
git remote remove origin
```

Removes the remote configuration from the local repository.

It does not delete the repository hosted on GitHub.

### What is Origin?

`origin` is the conventional name Git assigns to the remote when cloning a repository.

It is just a name; it is not a special Git keyword.

### What is Upstream?

`upstream` is commonly used as the name for the original repository when working with a fork.

Example:

```text
Original Repository
       |
       | upstream
       v
Your Fork on GitHub
       |
       | origin
       v
Your Local Repository
```

### Add Upstream

```bash
git remote add upstream https://github.com/original-owner/project.git
```

### Fetch Upstream Changes

```bash
git fetch upstream
```

### Compare Local and Remote Branches

```bash
git branch -a
```

### Origin vs Upstream

| Origin | Upstream |
|---|---|
| Usually your fork | Usually original repository |
| Used to push your changes | Used to fetch original changes |
| Points to your remote copy | Points to source repository |

---

## 11. Push, Pull & Fetch

These commands help synchronize local and remote repositories.

### 1. What is Push?

Push uploads local commits to a remote repository.

```bash
git push origin main
```

Pushes local `main` to remote `origin/main`.

### 2. What is Pull?

Pull fetches remote changes and integrates them into the current branch.

```bash
git pull origin main
```

By default, Git performs a fetch followed by an integration using merge, unless configured or instructed otherwise.

### 3. What is Fetch?

Fetch downloads remote updates and updates remote-tracking references.

```bash
git fetch origin
```

It does not automatically merge those changes into your current branch.

### Fetch vs Pull vs Push

| Command | Purpose |
|---|---|
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate remote changes |
| `git push` | Upload local commits |

### 4. First Push of a New Branch

```bash
git push -u origin feature-login
```

Uploads the branch and sets its upstream tracking branch.

After that, you can usually use:

```bash
git push
```

### 5. Push Rejected Error

Example:

```text
! [rejected] main -> main
(non-fast-forward)
```

Reason:

The remote branch contains commits that are not present in your local branch.

Solution:

```bash
git pull --rebase origin main
git push origin main
```

If conflicts occur, resolve them before continuing the rebase.

### 6. Check Tracking Information

```bash
git branch -vv
```

Displays local branches and their upstream tracking information.

### 7. Delete a Remote Branch

```bash
git push origin --delete feature-login
```

Deletes the remote branch.

### 8. Prune Deleted Remote Branch References

```bash
git fetch --prune
```

Removes stale remote-tracking references for branches that no longer exist on the remote.

---

## 12. Undo & Reset

Git provides different commands to undo changes.

Understand the difference before using them.

### 1. `git restore`

Used to restore files in the Working Directory or Staging Area.

Discard unstaged changes in a file:

```bash
git restore views.py
```

Restore all unstaged tracked-file changes:

```bash
git restore .
```

Unstage a file:

```bash
git restore --staged views.py
```

The second command removes the file from staging but keeps the working-directory changes.

### 2. `git reset`

Moves the current branch reference to another commit and can change the staging and working-directory state.

#### Soft Reset

```bash
git reset --soft HEAD~1
```

- Moves the branch back one commit.
- Keeps changes staged.
- Does not discard file changes.

#### Mixed Reset

```bash
git reset --mixed HEAD~1
```

- Moves the branch back one commit.
- Keeps file changes in the Working Directory.
- Unstages those changes.

This is the default reset mode.

```bash
git reset HEAD~1
```

#### Hard Reset

```bash
git reset --hard HEAD~1
```

- Moves the branch back one commit.
- Resets the Staging Area.
- Resets tracked Working Directory files.
- Discards uncommitted tracked-file changes.

**Warning:** This can permanently discard work if it is not recoverable elsewhere.

### Reset Comparison

| Reset Type | Commit | Staging | Working Directory |
|---|---|---|---|
| Soft | Moves back | Keeps changes staged | Keeps changes |
| Mixed | Moves back | Unstages changes | Keeps changes |
| Hard | Moves back | Resets | Resets tracked files |

### 3. `git revert`

Creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert <commit-id>
```

Useful when undoing a commit that has already been shared with other developers.

### Reset vs Revert

| Reset | Revert |
|---|---|
| Moves branch reference | Creates a new commit |
| Rewrites local branch history | Preserves existing history |
| Often used for local cleanup | Safer for shared history |

### Real-Time Example

You pushed a faulty commit to a shared branch.

Instead of resetting the shared branch:

```bash
git revert <commit-id>
git push origin main
```

This adds a new commit that reverses the faulty change.

---

## 13. Stash & Recovery

### What is Git Stash?

Git Stash temporarily saves changes from your Working Directory and Staging Area so you can switch branches without committing incomplete work.

Example:

You are working on a login feature. Suddenly, your team asks you to fix a production bug on another branch.

You can stash your incomplete work.

### 1. Save Changes

```bash
git stash
```

Saves tracked-file changes and cleans them from the Working Directory.

### 2. Save with a Message

```bash
git stash push -m "Login API work"
```

Adds a useful description to the stash entry.

### 3. View Stashes

```bash
git stash list
```

Example:

```text
stash@{0}: On feature-login: Login API work
stash@{1}: On main: Temporary changes
```

### 4. Apply Latest Stash

```bash
git stash apply
```

Applies the latest stash but keeps it in the stash list.

### 5. Pop Latest Stash

```bash
git stash pop
```

Applies the latest stash and removes it if the application succeeds.

### 6. Apply a Specific Stash

```bash
git stash apply stash@{1}
```

### 7. Remove a Stash

```bash
git stash drop stash@{0}
```

### 8. Delete All Stashes

```bash
git stash clear
```

Use carefully because this removes all stash entries.

### 9. Include Untracked Files

```bash
git stash -u
```

Includes untracked files in the stash.

### What is Reflog?

Reflog records changes to local Git references such as HEAD and branch tips.

It is useful for finding commits after accidental resets or branch changes.

```bash
git reflog
```

Example:

```text
a1b2c3d HEAD@{0}: reset: moving to HEAD~1
d4e5f6g HEAD@{1}: commit: Add login API
```

You can inspect the earlier commit:

```bash
git show d4e5f6g
```

Create a recovery branch:

```bash
git branch recovery-branch d4e5f6g
```

### Important Recovery Note

Reflog is local and entries can expire or be removed by cleanup. It is not a replacement for remote backups.

---

## 14. Rebase & Cherry-pick

### What is Rebase?

Rebase moves or replays commits onto another base commit.

It is commonly used to update a feature branch with the latest changes from the main branch.

### Example

Before rebase:

```text
main:    C1 → C2 → C3
              \
feature:       F1 → F2
```

After rebase:

```text
main:    C1 → C2 → C3
                       \
feature:                F1' → F2'
```

The feature commits are replayed on top of the latest main commit.

Their commit IDs change because they are new commits.

### 1. Rebase Feature Branch

```bash
git switch feature-login
git fetch origin
git rebase origin/main
```

Replays your feature commits on top of the latest fetched main branch.

### 2. Resolve Rebase Conflicts

If conflicts occur:

1. Open the conflicting files.
2. Resolve the conflicting code.
3. Stage resolved files.

```bash
git add views.py
```

Continue:

```bash
git rebase --continue
```

### 3. Abort Rebase

```bash
git rebase --abort
```

Cancels the current rebase and returns to the pre-rebase state.

### 4. Skip a Commit

```bash
git rebase --skip
```

Skips the current commit being replayed.

Use this only when you understand why the commit should be skipped.

### 5. Interactive Rebase

```bash
git rebase -i HEAD~3
```

Allows you to edit the last three commits.

Common operations:

| Operation | Purpose |
|---|---|
| pick | Keep commit |
| reword | Change commit message |
| edit | Stop and modify commit |
| squash | Combine commit with previous commit |
| fixup | Combine without keeping its message |
| drop | Remove commit |

### What is Cherry-pick?

Cherry-pick applies the changes introduced by a specific commit onto your current branch.

Example:

```text
main:    C1 → C2 → C3
                  |
                Fix F1

release: R1 → R2
```

You want only `Fix F1` in the release branch.

```bash
git switch release
git cherry-pick <commit-id>
```

Git creates a new commit containing the selected changes.

### Cherry-pick Conflict

Resolve the conflicting files and stage them:

```bash
git add .
git cherry-pick --continue
```

Abort:

```bash
git cherry-pick --abort
```

### Merge vs Rebase vs Cherry-pick

| Feature | Merge | Rebase | Cherry-pick |
|---|---|---|---|
| Purpose | Combine branches | Replay commits | Apply selected commit |
| History | Preserves branch history | Rewrites replayed commits | Creates new commit |
| Use case | Integrate feature branch | Update feature branch | Apply specific fix |

**Important:** Avoid rebasing commits that other developers already depend on unless the team has agreed to rewrite that history.

---

# Section 3 – Important Git Features

## 15. Tags & Commit Management

### What is a Git Tag?

A tag is a reference used to mark a specific commit.

Tags are commonly used for software releases.

Example:

```text
v1.0.0 → Initial release
v1.1.0 → New feature release
v1.1.1 → Bug fix release
```

### 1. Create a Lightweight Tag

```bash
git tag v1.0.0
```

Creates a simple reference to the current commit.

### 2. Create an Annotated Tag

```bash
git tag -a v1.0.0 -m "Version 1.0.0 release"
```

Creates a tag with metadata such as tagger, date, and message.

Annotated tags are generally preferred for releases.

### 3. List Tags

```bash
git tag
```

### 4. View Tag Information

```bash
git show v1.0.0
```

### 5. Tag a Specific Commit

```bash
git tag -a v1.0.0 <commit-id> -m "Release 1.0.0"
```

### 6. Push a Tag

```bash
git push origin v1.0.0
```

Push all tags:

```bash
git push origin --tags
```

### 7. Delete a Local Tag

```bash
git tag -d v1.0.0
```

### 8. Delete a Remote Tag

```bash
git push origin --delete v1.0.0
```

### Semantic Versioning

Semantic Versioning follows:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

| Version Part | Meaning |
|---|---|
| MAJOR | Breaking changes |
| MINOR | Backward-compatible new features |
| PATCH | Backward-compatible bug fixes |

### What is `git commit --amend`?

Used to modify the latest commit.

Change the latest commit message:

```bash
git commit --amend -m "Add user login API"
```

Add newly staged changes to the previous commit:

```bash
git add .
git commit --amend --no-edit
```

This creates a replacement commit, so the commit ID changes.

Avoid amending commits already shared with others unless history rewriting is coordinated.

### Reset the Last Commit

Keep changes staged:

```bash
git reset --soft HEAD~1
```

Keep changes but unstage them:

```bash
git reset HEAD~1
```

Discard the commit and tracked file changes:

```bash
git reset --hard HEAD~1
```

Use the hard reset only when you intentionally want to discard those changes.

---

## 16. Git Configuration & File Management

### What is `.gitignore`?

`.gitignore` is a file that tells Git which untracked files and directories to ignore.

It is commonly used for:
- Python cache files.
- Virtual environments.
- Environment variables.
- Build output.
- IDE configuration.
- Temporary files.

### Example `.gitignore` for Django

```gitignore
# Python cache
__pycache__/
*.py[cod]

# Virtual environment
venv/
.env/
.venv/

# Environment variables
.env
.env.*

# Django
*.log
db.sqlite3
media/

# IDE
.vscode/
.idea/

# Build files
build/
dist/

# Operating system
.DS_Store
Thumbs.db
```

### Important `.gitignore` Note

`.gitignore` does not automatically stop tracking files that are already tracked by Git.

If `.env` is already tracked:

```bash
git rm --cached .env
```

Then commit the change:

```bash
git add .gitignore
git commit -m "Ignore environment configuration"
```

### 1. Remove a File from Git

```bash
git rm file.txt
```

Removes the file from the Working Directory and stages its deletion.

### 2. Stop Tracking Without Deleting Locally

```bash
git rm --cached file.txt
```

Removes the file from Git tracking but keeps the local file.

### 3. Remove a Directory

```bash
git rm -r folder/
```

Removes the directory and stages its deletion.

### 4. Rename or Move a File

```bash
git mv old-name.py new-name.py
```

Moves or renames a file and stages the operation.

### 5. What are Git Aliases?

Aliases are shortcuts for commonly used Git commands.

Create an alias:

```bash
git config --global alias.st status
```

Now use:

```bash
git st
```

More examples:

```bash
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm "commit -m"
git config --global alias.lg "log --oneline --graph --all"
```

### 6. Tracked vs Untracked Files

| Tracked | Untracked |
|---|---|
| Already known to Git | Not yet tracked by Git |
| Can be modified or deleted | New file not staged or committed |
| Appears in Git status when changed | Appears as untracked |

### Check Ignored Files

```bash
git status --ignored
```

Find why a file is ignored:

```bash
git check-ignore -v .env
```

---

# Section 4 – GitHub & Collaboration

## 17. GitHub Fundamentals

### What is GitHub?

GitHub is a cloud-based platform for hosting Git repositories and collaborating on software development.

It provides:
- Repository hosting.
- Pull Requests.
- Code reviews.
- Issues.
- Projects.
- Releases.
- GitHub Actions.
- Security features.

### What is a GitHub Repository?

A GitHub repository is an online project repository that stores source code, files, and Git history.

Example:

```text
github.com/username/todo-management
```

### Types of Repository Visibility

#### 1. Public Repository

Anyone can view the repository.

Useful for:
- Open-source projects.
- Public libraries.
- Portfolio projects.

#### 2. Private Repository

Only authorized users can access it.

Useful for:
- Company applications.
- Internal projects.
- Private source code.

#### 3. Internal Repository

Available in supported GitHub Enterprise organization configurations.

It is visible to members of the enterprise account, subject to the applicable access settings.

### Create a GitHub Repository

1. Log in to GitHub.
2. Click **New repository**.
3. Enter repository name.
4. Add a description.
5. Select Public or Private.
6. Optionally initialize with README.
7. Click Create repository.

### What is README.md?

`README.md` is the main documentation file for a repository.

It explains:
- Project purpose.
- Features.
- Technology stack.
- Installation.
- Configuration.
- Usage.
- API details.
- Contribution guidelines.

Example:

```markdown
# Todo Management System

A task management application built using Django REST Framework.

## Features

- User authentication
- Create tasks
- Update tasks
- Delete tasks
- View tasks

## Technology Stack

- Python
- Django
- Django REST Framework
- PostgreSQL

## Installation

pip install -r requirements.txt

## Run Application

python manage.py runserver
```

### Connect Local Repository to GitHub

If you already have a local repository:

```bash
git remote add origin https://github.com/username/project.git
```

Rename the current branch:

```bash
git branch -M main
```

Push the code:

```bash
git push -u origin main
```

### Existing GitHub Repository to Local

```bash
git clone https://github.com/username/project.git
```

### HTTPS vs SSH

| HTTPS | SSH |
|---|---|
| Uses HTTPS URL | Uses SSH URL |
| Can authenticate using GitHub credentials or token-based authentication | Uses SSH key authentication |
| Easy to start with | Convenient for repeated development |
| Example: `https://github.com/user/repo.git` | Example: `git@github.com:user/repo.git` |

### Configure SSH Authentication

Generate a key:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Start the SSH agent and add the private key using your operating system's supported commands.

On many macOS/Linux environments:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Copy the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to GitHub:

**GitHub → Settings → SSH and GPG keys → New SSH key**

Test the connection:

```bash
ssh -T git@github.com
```

**Security:** Never share your private SSH key. Only upload the public key ending in `.pub`.

---

## 18. Fork & Pull Request

### What is Fork?

A fork is a GitHub-hosted copy of another repository under your own GitHub account or organization.

It allows you to contribute to a repository without directly modifying the original repository.

### Fork Workflow

```text
Original Repository
        |
        | Fork
        v
Your GitHub Repository
        |
        | Clone
        v
Your Local Computer
        |
        | Make Changes
        v
Push Feature Branch
        |
        | Create Pull Request
        v
Original Repository
```

### Fork vs Clone

| Fork | Clone |
|---|---|
| Creates a hosted copy on GitHub | Downloads a repository locally |
| Happens on GitHub | Happens on your computer |
| Creates an independent repository | Creates a local working copy |

### What is a Pull Request?

A Pull Request (PR) is a GitHub feature used to propose changes from one branch or repository into another.

It allows the team to:
- Review code.
- Discuss changes.
- Suggest improvements.
- Run automated checks.
- Approve changes.
- Merge changes.

### Step-by-Step Fork Workflow

#### Step 1: Fork Repository

Open the original GitHub repository and click **Fork**.

#### Step 2: Clone Your Fork

```bash
git clone https://github.com/your-username/project.git
```

#### Step 3: Add Original Repository as Upstream

```bash
git remote add upstream https://github.com/original-owner/project.git
```

#### Step 4: Create a Feature Branch

```bash
git switch -c feature/add-login
```

#### Step 5: Make Changes and Commit

```bash
git add .
git commit -m "Add login feature"
```

#### Step 6: Push to Your Fork

```bash
git push -u origin feature/add-login
```

#### Step 7: Create Pull Request

On GitHub:

1. Open your fork.
2. Select the feature branch.
3. Click **Compare & pull request**.
4. Select the original repository and target branch.
5. Add a title and description.
6. Create the Pull Request.

### What is Code Review?

Code review is the process of examining code changes before merging them.

Reviewers check:
- Code quality.
- Logic.
- Security.
- Performance.
- Naming conventions.
- Test coverage.
- Possible bugs.

### PR Review Actions

| Action | Meaning |
|---|---|
| Approve | Reviewer approves changes |
| Comment | Reviewer provides feedback |
| Request changes | Reviewer asks for modifications |

### Update PR After Review

Make requested changes locally:

```bash
git add .
git commit -m "Address PR review comments"
git push
```

The existing Pull Request updates automatically because it uses the same branch.

### Merge Pull Request

GitHub supports different merge strategies:

#### 1. Merge Commit

Combines the branch histories and creates a merge commit.

#### 2. Squash and Merge

Combines the feature branch commits into one commit on the target branch.

#### 3. Rebase and Merge

Replays commits onto the target branch without creating a merge commit.

The available merge methods depend on repository settings.

### Sync Fork with Original Repository

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

This fetches changes from the original repository, merges them into your local main branch, and pushes the updated branch to your fork.

---

## 19. Team Collaboration & CI/CD

### What is Team Collaboration in Git?

Team collaboration means multiple developers working on the same project using branches, commits, remote repositories, and Pull Requests.

### Feature Branch Workflow

A common workflow:

```text
main
 |
 |---- feature/login
 |
 |---- feature/register
 |
 |---- bugfix/payment-error
```

Each developer works on a separate branch and creates a Pull Request.

### Common Branch Strategy

#### Main Branch

Contains production-ready code.

```text
main
```

#### Develop Branch

Used in teams that maintain a separate integration branch for upcoming features.

```text
develop
```

#### Feature Branch

Used for new features.

```text
feature/user-login
```

#### Bugfix Branch

Used to fix bugs.

```text
bugfix/login-error
```

#### Hotfix Branch

Used for urgent production fixes.

```text
hotfix/payment-failure
```

Not every team needs a `develop` branch. Branch strategies depend on the project and release process.

### GitHub Issues

An Issue is used to track:
- Bugs.
- Feature requests.
- Tasks.
- Improvements.
- Questions.

Example:

```text
Issue #25: Implement user authentication

Description:
Create login and registration APIs.

Tasks:
- Create serializer
- Create API views
- Add validation
- Write test cases
```

### GitHub Labels

Labels categorize issues and Pull Requests.

Examples:

```text
bug
enhancement
documentation
good first issue
priority: high
```

### GitHub Milestones

Milestones group issues and Pull Requests around a target or release.

Example:

```text
Milestone: Version 1.0

- Login API
- Registration API
- Password reset
- API testing
```

### GitHub Projects

GitHub Projects helps teams organize and track work.

Common views:
- Board.
- Table.
- Roadmap.

Example board:

```text
Todo          In Progress       Done
-----         -----------       ----
Login API     Registration      User Model
Payment API   Password Reset    API Setup
```

### GitHub Releases

A Release represents a published version of your software.

Example:

```text
v1.0.0
v1.1.0
v1.1.1
```

Releases commonly include:
- Version tag.
- Release title.
- Release notes.
- Downloadable assets.

### What is CI/CD?

CI/CD is a software development practice that automates building, testing, and delivering applications.

**CI – Continuous Integration**

Developers frequently integrate code changes into a shared repository. Automated builds and tests help detect problems early.

**CD – Continuous Delivery / Continuous Deployment**

- Continuous Delivery: Code is automatically prepared for release, with production release typically requiring approval or a manual step.
- Continuous Deployment: Changes that pass the required pipeline checks are automatically deployed to production.

### What is GitHub Actions?

GitHub Actions is GitHub's automation platform.

It can automate:
- Testing.
- Code quality checks.
- Builds.
- Docker image creation.
- Deployment.
- Scheduled tasks.

### GitHub Actions Workflow Structure

Workflow files are stored in:

```text
.github/workflows/
```

Example:

```text
project/
    .github/
        workflows/
            ci.yml
    manage.py
    requirements.txt
```

### Important GitHub Actions Terms

| Term | Meaning |
|---|---|
| Workflow | Complete automation process |
| Event | Activity that triggers a workflow |
| Job | Group of steps executed on a runner |
| Step | Individual task in a job |
| Action | Reusable automation component |
| Runner | Machine that executes jobs |
| Artifact | File produced by a workflow |
| Secret | Sensitive configuration value |

### Example GitHub Actions CI Pipeline for Django

Create:

`.github/workflows/ci.yml`

```yaml
name: Django CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Django tests
        run: |
          python manage.py test
```

### Explanation

**1. Workflow name**

```yaml
name: Django CI
```

Defines the workflow name.

**2. Trigger**

```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
```

Runs when code is pushed to `main` or when a Pull Request targets `main`.

**3. Runner**

```yaml
runs-on: ubuntu-latest
```

Uses a GitHub-hosted Ubuntu runner.

**4. Checkout**

```yaml
uses: actions/checkout@v4
```

Checks out the repository code.

**5. Setup Python**

```yaml
uses: actions/setup-python@v5
```

Sets up the required Python version.

**6. Install Dependencies**

```yaml
pip install -r requirements.txt
```

Installs the project dependencies.

**7. Run Tests**

```yaml
python manage.py test
```

Runs Django tests.

The example assumes your project dependencies and test configuration are sufficient for the runner environment. If your application requires PostgreSQL, Redis, or other services, configure them in the workflow.

### CI Pipeline Flow

```text
Developer Push
      |
      v
GitHub Repository
      |
      v
GitHub Actions Trigger
      |
      v
Checkout Code
      |
      v
Install Dependencies
      |
      v
Run Tests
      |
      v
Success / Failure
```

### GitHub Actions Secrets

Secrets are used to store sensitive information.

Examples:
- Database passwords.
- API keys.
- Deployment credentials.
- Cloud access keys.

Add secrets under:

**Repository → Settings → Secrets and variables → Actions**

Access a secret in a workflow:

```yaml
env:
  API_KEY: ${{ secrets.API_KEY }}
```

Never hardcode passwords or API keys in your repository.

### CI vs CD

| CI | CD |
|---|---|
| Integrates code changes | Delivers or deploys applications |
| Runs tests and builds | Publishes or deploys successful builds |
| Finds issues early | Automates software delivery |

---

# Section 5 – Practical Developer Reference

## 20. Real-Time Workflow & Troubleshooting

### Real-Time Developer Workflow

Consider a team developing a Django REST API.

The project has:
- One main branch.
- Multiple developers.
- GitHub as the remote repository.
- Pull Requests for code reviews.
- GitHub Actions for automated tests.

### Step 1: Clone the Repository

```bash
git clone https://github.com/company/todo-management.git
```

Downloads the project to your computer.

### Step 2: Navigate to Project

```bash
cd todo-management
```

### Step 3: Check Current Branch

```bash
git branch --show-current
```

### Step 4: Get Latest Changes

```bash
git pull origin main
```

Updates your local main branch with remote changes.

### Step 5: Create Feature Branch

```bash
git switch -c feature/task-api
```

Creates a separate branch for your task.

### Step 6: Write Code

Example:

```text
tasks/
    models.py
    serializers.py
    views.py
    urls.py
    tests.py
```

### Step 7: Check Changes

```bash
git status
```

### Step 8: Review Changes

```bash
git diff
```

### Step 9: Stage Changes

```bash
git add .
```

### Step 10: Commit Changes

```bash
git commit -m "Add task management API"
```

### Step 11: Push Feature Branch

```bash
git push -u origin feature/task-api
```

### Step 12: Create Pull Request

On GitHub:

1. Open the repository.
2. Select your feature branch.
3. Create a Pull Request.
4. Add a description.
5. Request code review.

### Step 13: CI Pipeline Executes

GitHub Actions automatically runs the configured checks.

Example:

```text
Pull Request
     |
     v
GitHub Actions
     |
     v
Install Dependencies
     |
     v
Run Tests
     |
     v
Checks Passed?
   /      \
 Yes       No
  |         |
Review    Fix Errors
  |
Approve
  |
Merge
```

### Step 14: Update Local Main

After the Pull Request is merged:

```bash
git switch main
git pull origin main
```

### Step 15: Delete Local Feature Branch

```bash
git branch -d feature/task-api
```

### Complete Workflow Commands

```bash
# Clone
git clone <repository-url>

# Navigate
cd <project-folder>

# Update main
git switch main
git pull origin main

# Create feature branch
git switch -c feature/my-feature

# Check changes
git status
git diff

# Stage and commit
git add .
git commit -m "Add my feature"

# Push branch
git push -u origin feature/my-feature

# After PR merge
git switch main
git pull origin main

# Delete feature branch
git branch -d feature/my-feature
```

---

### Common Git Errors & Solutions

#### 1. Fatal: Not a Git Repository

Error:

```text
fatal: not a git repository
```

Reason:

You are outside a Git repository or the directory does not contain a valid Git working tree.

Solution:

```bash
cd project-folder
git status
```

If it is a new project:

```bash
git init
```

#### 2. Push Rejected – Non-Fast-Forward

Error:

```text
! [rejected] main -> main
(non-fast-forward)
```

Reason:

The remote branch has commits that your local branch does not have.

Solution:

```bash
git pull --rebase origin main
git push origin main
```

Resolve any conflicts before continuing.

#### 3. Merge Conflict

Error:

```text
CONFLICT (content): Merge conflict in views.py
```

Reason:

Git cannot automatically combine changes.

Solution:

```bash
# Edit and resolve the file

git add views.py
git commit
```

If the merge should be cancelled:

```bash
git merge --abort
```

#### 4. Forgot to Add a File Before Commit

Solution:

```bash
git add missing-file.py
git commit --amend --no-edit
```

This modifies the latest commit. Avoid amending a commit already shared with others unless coordinated.

#### 5. Committed to the Wrong Branch

If the commit is not yet shared, one approach is:

```bash
# Create a branch at the current commit
git branch feature-correct-branch

# Return to the original branch
git switch main

# Move main back if the commit should be removed from it
git reset --hard HEAD~1
```

**Warning:** Only use the hard reset when you are certain the commit and any uncommitted tracked-file changes can be discarded from that branch.

If the commit has already been pushed or shared, coordinate with the team before rewriting history. A revert may be safer.

#### 6. Accidentally Deleted a File

Restore a file from the latest commit:

```bash
git restore filename.py
```

If the deletion was committed, find an earlier commit:

```bash
git log -- filename.py
```

Restore the file from a known commit:

```bash
git restore --source=<commit-id> -- filename.py
```

Then commit the restored file if needed.

#### 7. Wrong Commit Message

```bash
git commit --amend -m "Correct commit message"
```

Changes the latest commit message.

#### 8. Accidentally Staged a File

```bash
git restore --staged filename.py
```

Removes it from staging without discarding the file changes.

#### 9. Need to Recover a Previous Commit

```bash
git reflog
```

Find the required commit:

```bash
git show <commit-id>
```

Create a recovery branch:

```bash
git branch recovery-branch <commit-id>
```

#### 10. Authentication Failed

Possible reasons:
- Invalid credentials.
- Incorrect remote URL.
- Missing SSH key.
- Missing or expired access token.
- Insufficient repository permissions.

Check remote URL:

```bash
git remote -v
```

Test SSH authentication:

```bash
ssh -T git@github.com
```

For HTTPS, use GitHub's supported authentication methods rather than your account password.

#### 11. Accidentally Committed `.env`

Remove it from tracking:

```bash
git rm --cached .env
```

Add it to `.gitignore`:

```gitignore
.env
```

Commit the change:

```bash
git add .gitignore
git commit -m "Stop tracking environment file"
```

**Important:** If the file contained a real password, API key, or token, removing it from the latest commit is not enough. Rotate the exposed credential and follow your organization's secret-removal process.

---

### Git Daily Command Cheat Sheet

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone` | Clone repository |
| `git status` | Check file status |
| `git add .` | Stage changes |
| `git commit -m "message"` | Create commit |
| `git log --oneline` | View commit history |
| `git diff` | View unstaged changes |
| `git branch` | List local branches |
| `git switch main` | Switch branch |
| `git switch -c feature` | Create and switch branch |
| `git merge branch` | Merge branch |
| `git rebase main` | Rebase onto main |
| `git remote -v` | View remotes |
| `git fetch` | Download remote updates |
| `git pull` | Fetch and integrate changes |
| `git push` | Push commits |
| `git stash` | Temporarily save changes |
| `git stash pop` | Apply and remove latest stash |
| `git reset --soft HEAD~1` | Undo commit, keep staged changes |
| `git reset --hard HEAD~1` | Undo commit and reset tracked files |
| `git revert <id>` | Create a commit reversing another commit |
| `git reflog` | View local reference history |
| `git tag` | List tags |
| `git cherry-pick <id>` | Apply a specific commit |
| `git blame file.py` | Inspect line history |
| `git restore file.py` | Restore file changes |

---

# Final Quick Reference

## Git Architecture

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository
```

## Branch Collaboration

```text
main
 |
 |---- feature/login
 |
 |---- feature/register
 |
 |---- bugfix/payment
          |
          v
     Pull Request
          |
          v
       Code Review
          |
          v
         Merge
          |
          v
         main
```

## GitHub CI/CD

```text
Developer
    |
    v
Git Push
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Build & Test
    |
    v
Code Review
    |
    v
Merge
    |
    v
Deployment
```

## Important Things to Remember

1. Git tracks changes in your project.
2. GitHub hosts Git repositories and supports collaboration.
3. Working Directory is where you edit files.
4. Staging Area is where you prepare changes.
5. Commit records changes in local history.
6. Push sends commits to a remote repository.
7. Fetch downloads remote updates without integrating them.
8. Pull fetches and integrates remote changes.
9. Branches allow independent development.
10. Merge combines branch changes.
11. Rebase replays commits onto another base.
12. Revert creates a new commit that reverses previous changes.
13. Reset moves a branch reference and may change files.
14. Stash temporarily saves uncommitted changes.
15. Reflog helps recover previous local reference positions.
16. Tags identify important commits, often releases.
17. Pull Requests support code review and collaboration.
18. GitHub Actions automates testing, building, and deployment.

---

**End of Git & GitHub Developer Reference**

*Use this README as a practical reference while working on real-world projects with Git, GitHub, Python, Django, Docker, and CI/CD.*
