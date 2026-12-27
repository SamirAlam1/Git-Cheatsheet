# Git & GitHub Cheatsheet

A practical, organized command reference for developers who use Git and
GitHub to manage projects, track changes, collaborate, and troubleshoot
common issues.

Whether you are starting with Git or need a quick reminder while working
on a project, this repository keeps commonly used commands and workflows
in one place.

## What's Included

The repository currently contains one main reference:

-   **[Git & GitHub Command
    Handbook](Git_and_GitHub_Command_Handbook.md)** --- a detailed
    command guide with explanations, examples, recommended workflows,
    and safety notes.

The handbook is organized into these topics:

  -----------------------------------------------------------------------
  Topic                               What you'll find
  ----------------------------------- -----------------------------------
  Git setup                           Check Git installation and
                                      configure your identity

  Repository basics                   Initialize or clone a repository

  Status and changes                  Check status and inspect file
                                      differences

  Commits                             Stage files, commit changes, and
                                      review history

  Remote repositories                 Add, inspect, and update GitHub
                                      remotes

  Push and pull                       Sync local work with GitHub

  Branches                            Create, switch, rename, and delete
                                      branches

  Merge and rebase                    Integrate branches and resolve
                                      conflicts

  Undo and recovery                   Restore files, undo commits, and
                                      use stash/reflog

  Tags and releases                   Create and manage version tags

  File management                     Search history, use `.gitignore`,
                                      rename, and remove files

  Git LFS                             Track large files

  Troubleshooting                     Understand and fix common Git
                                      errors

  Daily workflow                      Follow a practical routine for
                                      regular development
  -----------------------------------------------------------------------

## Getting Started

1.  Install [Git](https://git-scm.com/downloads) on your computer.
2.  Open the project folder in VS Code, PowerShell, Command Prompt, or
    your preferred terminal.
3.  Open the [Git & GitHub Command
    Handbook](Git_and_GitHub_Command_Handbook.md).
4.  Find the task you want to perform and use the corresponding command.
5.  Replace example placeholders such as `USERNAME`, `REPOSITORY`,
    `BRANCH`, and `COMMIT_ID` with your actual values.

> **Note:** Run Git commands from inside the relevant project directory
> unless the command specifically says otherwise.

## A Typical Git Workflow

For a project that is already connected to a remote GitHub repository:

``` bash
# Check the current repository status
git status

# Get the latest remote changes
git pull --rebase

# Stage your changes
git add .

# Review the staged changes
git diff --staged

# Create a commit
git commit -m "Describe your changes"

# Push your commit to GitHub
git push
```

For first-time repository setup and more detailed workflows, refer to
the handbook.

## Important Safety Tips

-   Run `git status` before and after important operations.
-   Review changes with `git diff` before committing.
-   Never commit passwords, API keys, access tokens, or other secrets.
-   Use `git revert` when you need to reverse a commit that has already
    been shared.
-   Be careful with commands such as `git reset --hard`, `git clean`,
    and `git restore`; they can permanently discard work.
-   Avoid force-pushing unless you understand its impact on the remote
    branch.

## Who Is This For?

-   Students learning Git and GitHub.
-   Developers who want a quick command reference.
-   Anyone working with repositories through VS Code or a terminal.
-   Contributors who need reminders about branching, collaboration, and
    troubleshooting.

## Contributing

Suggestions, corrections, and additional practical examples are welcome.

1.  Fork the repository.
2.  Create a branch for your changes.
3.  Make your updates.
4.  Commit with a clear message.
5.  Open a pull request describing your contribution.

## Repository

**Git-Cheatsheet**\
[View the repository on
GitHub](https://github.com/SamirAlam1/Git-Cheatsheet)

------------------------------------------------------------------------

## Author & Ownership

**Created and Maintained by [Samir Alam](https://github.com/SamirAlam1)**

This repository is created and managed by Samir Alam as a personal learning resource and quick reference for Git and GitHub commands.

- **Author:** Samir Alam
- **GitHub:** [@SamirAlam1](https://github.com/SamirAlam1)
- **Repository:** [Git-Cheatsheet](https://github.com/SamirAlam1/Git-Cheatsheet)

---

⭐ If you find this repository helpful, consider giving it a star!
