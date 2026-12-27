# Git & GitHub Command Handbook

A practical reference for using Git from VS Code, PowerShell, or a
terminal. Commands are grouped by task, with common workflows and safety
notes.

> **Before you start:** Run commands from inside your project folder.
> Replace placeholders such as `YOUR_NAME`, `YOUR_EMAIL`, `BRANCH`,
> `URL`, and `COMMIT_ID` with your own values.

------------------------------------------------------------------------

## 1. Check Git installation and configure your identity

``` bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global --list
git config --list
```

Set an option for only the current repository (omit `--global`):

``` bash
git config user.name "Your Name"
git config user.email "you@example.com"
```

Useful configuration:

``` bash
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
```

## 2. Create or download a repository

``` bash
git init
git init -b main
git clone https://github.com/USERNAME/REPOSITORY.git
git clone https://github.com/USERNAME/REPOSITORY.git my-folder
```

-   `git init` starts Git tracking in the current folder.
-   `git clone` downloads a repository, including its history.
-   Do not run `git init` repeatedly as a routine step; it reinitializes
    the existing repository.

## 3. Check repository status and inspect changes

``` bash
git status
git status --short
git diff
git diff --staged
git diff -- filename
git diff BRANCH..main
```

Show what changed: - `git status`: current branch and
staged/unstaged/untracked files. - `git diff`: unstaged changes. -
`git diff --staged`: changes staged for the next commit.

## 4. Stage, commit, and review commits

``` bash
git add filename
git add .
git add -A
git add -p
git commit -m "Add practical 1"
git commit
git commit --amend
git commit --amend -m "Updated commit message"
git log
git log --oneline
git log --oneline --graph --decorate --all
git show
git show COMMIT_ID
git show --stat COMMIT_ID
```

Notes: - `git add .` stages changes under the current directory. -
`git add -A` stages additions, modifications, and deletions throughout
the working tree. - `git add -p` lets you stage selected parts of
files. - `git commit --amend` changes the latest commit. Avoid amending
a commit that has already been shared unless you understand the
consequences.

## 5. Connect to a GitHub remote

``` bash
git remote -v
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
git remote get-url origin
git remote show origin
git remote rename origin upstream
git remote remove origin
```

`origin` is only a conventional remote name; it is not a special
requirement.

## 6. Push and pull changes

``` bash
git fetch origin
git pull
git pull origin main
git pull --rebase origin main
git push
git push -u origin main
git push origin BRANCH
git push origin --delete BRANCH
```

-   `git fetch` downloads remote updates but does not integrate them
    into your current branch.
-   `git pull` fetches and integrates remote changes.
-   `git pull --rebase origin main` replays your local commits on top of
    the latest `origin/main`.
-   `git push -u origin main` pushes `main` and sets its upstream, so
    later `git push` usually works.

**Typical first push when the GitHub repository is empty:**

``` bash
git init
git branch -M main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

If `origin` already exists, update it instead of adding it again:

``` bash
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

If GitHub created a README, license, or `.gitignore` and your local
repository also has separate commits, integrate the remote history
before pushing:

``` bash
git pull --rebase origin main
git push -u origin main
```

If Git reports **unrelated histories**, stop and inspect both versions.
Only if you intentionally want to combine two independently created
histories, use:

``` bash
git pull origin main --allow-unrelated-histories
```

Resolve any conflicts, then commit/continue as Git instructs and push.

## 7. Branch management

``` bash
git branch
git branch -a
git branch BRANCH
git switch BRANCH
git switch -c BRANCH
git checkout BRANCH
git checkout -b BRANCH
git branch -m NEW_NAME
git branch -d BRANCH
git branch -D BRANCH
git merge BRANCH
```

Prefer `git switch` for changing branches: - `git switch BRANCH`: switch
to an existing branch. - `git switch -c BRANCH`: create and switch to a
new branch. - `git branch -d BRANCH`: delete a branch that Git considers
merged. - `git branch -D BRANCH`: force-delete a local branch; may
discard unmerged work.

## 8. Merge and rebase

``` bash
git merge BRANCH
git merge --abort
git rebase main
git rebase --continue
git rebase --abort
git rebase --skip
```

When a conflict occurs: 1. Run `git status` to identify conflicted
files. 2. Open each file and resolve the conflict markers (`<<<<<<<`,
`=======`, `>>>>>>>`). 3. Save the resolved files. 4. For a merge, stage
the resolved files and complete the merge commit if Git asks. 5. For a
rebase, stage the resolved files and run `git rebase --continue`.

Example rebase resolution:

``` bash
git add filename
git rebase --continue
```

To cancel the rebase and return to its pre-rebase state:

``` bash
git rebase --abort
```

Do not run `git push` while a merge or rebase is still unresolved.

## 9. Undo changes and recover work

### Discard or unstage changes

``` bash
git restore filename
git restore .
git restore --staged filename
git reset
```

-   `git restore filename` discards unstaged edits in that file. **Those
    edits may be unrecoverable.**
-   `git restore --staged filename` removes a file from the staging area
    but keeps its edits.
-   `git reset` (without a commit) unstages staged changes while keeping
    working files.

### Undo commits

``` bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert COMMIT_ID
```

-   `--soft`: moves the branch pointer back and keeps changes staged.
-   `--mixed` (default): moves the branch pointer back and keeps changes
    unstaged.
-   `--hard`: resets the branch and working files. **Can permanently
    discard local work.**
-   `git revert`: makes a new commit that reverses an earlier commit;
    usually the safer choice for commits already pushed/shared.

### Stash temporary work

``` bash
git stash
git stash push -m "Work in progress"
git stash list
git stash show -p
git stash apply
git stash pop
git stash drop
git stash clear
```

`apply` restores a stash but keeps it in the stash list. `pop` restores
it and removes it if successful. `drop` and `clear` delete stash
entries.

### Find previous states

``` bash
git reflog
git reflog --oneline
git fsck --lost-found
```

`git reflog` can help locate earlier branch positions after an
accidental reset or rebase. Recovery may require creating a branch from
a reflog commit.

## 10. Tags and releases

``` bash
git tag
git tag v1.0.0
git tag -a v1.0.0 -m "Version 1.0.0"
git show v1.0.0
git push origin v1.0.0
git push origin --tags
git tag -d v1.0.0
git push origin --delete v1.0.0
```

Annotated tags are generally preferable for release versions.

## 11. Search and inspect file history

``` bash
git grep "search text"
git log -- filename
git blame filename
git ls-files
git ls-files --deleted
```

-   `git grep` searches tracked files.
-   `git log -- filename` shows commits that changed a file.
-   `git blame filename` shows the commit/author associated with each
    line.

## 12. Ignore files with `.gitignore`

Create a `.gitignore` file in the repository root and add patterns such
as:

``` gitignore
# Dependencies
node_modules/

# Environment secrets
.env
.env.*

# Build output
dist/
build/

# Logs
*.log

# Editor / operating system
.vscode/
.DS_Store
Thumbs.db
```

Useful commands:

``` bash
git check-ignore -v filename
git status --ignored
```

If a file is already tracked, adding it to `.gitignore` does not untrack
it. To stop tracking it while keeping the local file:

``` bash
git rm --cached filename
git commit -m "Stop tracking ignored file"
```

Never commit passwords, API keys, tokens, private keys, or other
secrets.

## 13. Delete or rename files

``` bash
git rm filename
git rm --cached filename
git mv old-name new-name
```

-   `git rm` removes the file and stages the deletion.
-   `git rm --cached` removes it from Git tracking but leaves the local
    file.
-   `git mv` renames/moves a tracked file and stages the change.

## 14. Git LFS (large files)

If a repository uses Git Large File Storage:

``` bash
git lfs version
git lfs install
git lfs track "*.psd"
git lfs track "*.zip"
git lfs ls-files
git lfs status
```

After adding or changing LFS tracking patterns, commit `.gitattributes`:

``` bash
git add .gitattributes
git commit -m "Configure Git LFS tracking"
```

Install Git LFS on the computer before pushing to a repository that
requires it. Do not delete Git hooks just to bypass an LFS error.

## 15. Clean untracked files (use carefully)

``` bash
git clean -n
git clean -f
git clean -fd
```

-   `git clean -n` previews what would be deleted.
-   `git clean -f` deletes untracked files.
-   `git clean -fd` also deletes untracked directories.

**Always run `git clean -n` first.** These commands can delete files
that Git is not tracking.

## 16. Common errors and what to do

### `remote origin already exists`

``` bash
git remote -v
git remote set-url origin https://github.com/USERNAME/REPOSITORY.git
```

### `rejected (fetch first)` or `non-fast-forward`

The remote branch has commits your local branch does not have. Inspect
status, then integrate the remote branch:

``` bash
git status
git fetch origin
git pull --rebase origin main
git push origin main
```

If conflicts occur, resolve them before continuing.

### `cannot pull with rebase: You have unstaged changes`

Commit your work or stash it first:

``` bash
git status
git add .
git commit -m "Save local changes"
```

Or:

``` bash
git stash push -m "Before pulling"
git pull --rebase origin main
git stash pop
```

Review the changes before using `git add .`; do not accidentally commit
secrets or generated files.

### `CONFLICT (content): Merge conflict`

Resolve the conflict markers in the affected file, save it, and stage
it. Then follow the command Git requests:

``` bash
# During a rebase
git add filename
git rebase --continue

# During a merge
git add filename
git commit
```

### `src refspec main does not match any`

Check whether you have a commit and confirm your branch name:

``` bash
git status
git branch --show-current
git log --oneline -1
```

If there are no commits yet:

``` bash
git add .
git commit -m "Initial commit"
```

### `git-lfs was not found on your path`

Install Git LFS for your operating system, then run:

``` bash
git lfs install
git lfs version
git push
```

## 17. Everyday workflow (recommended)

For a project already connected to GitHub:

``` bash
# 1. Check the current state
git status

# 2. Get the latest remote changes
git pull --rebase

# 3. Stage your work
git add .

# 4. Review what will be committed
git diff --staged

# 5. Commit
git commit -m "Add practical 1"

# 6. Push
git push
```

If the project is shared with other people, pull before starting work
and before pushing. Resolve any conflicts rather than overwriting other
people's changes.

## 18. Quick command cheat sheet

  Task                   Command
  ---------------------- ---------------------------------
  Check status           `git status`
  Initialize             `git init`
  Clone                  `git clone URL`
  Stage all changes      `git add .`
  Commit                 `git commit -m "message"`
  Push                   `git push`
  Pull with rebase       `git pull --rebase`
  Fetch remote changes   `git fetch`
  View branches          `git branch -a`
  Create/switch branch   `git switch -c BRANCH`
  Switch branch          `git switch BRANCH`
  Merge branch           `git merge BRANCH`
  View history           `git log --oneline`
  View remotes           `git remote -v`
  Unstage file           `git restore --staged filename`
  Stash work             `git stash`
  Restore stash          `git stash pop`
  Cancel rebase          `git rebase --abort`
  Continue rebase        `git rebase --continue`
  Undo shared commit     `git revert COMMIT_ID`

------------------------------------------------------------------------

## Safety reminders

1.  Run `git status` before and after important Git operations.
2.  Review `git diff` and `git diff --staged` before committing.
3.  Do not use `git push --force` as a routine fix. It can overwrite
    remote history.
4.  Prefer `git revert` for undoing commits that have already been
    pushed.
5.  Be careful with `git reset --hard`, `git restore`, `git clean`, and
    branch deletion; they can discard work.
6.  Never push secrets or credentials to GitHub.
7.  Keep meaningful commit messages, such as `Add practical 2` or
    `Update README`.
