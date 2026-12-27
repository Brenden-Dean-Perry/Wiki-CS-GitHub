[← Git and GitHub Guide](../README.md) | [Next: GitHub Releases →](02-GitHub-Releases.md)

# Common Git Commands

The most common Git commands are used for setting up projects, saving work, and collaborating with others. Replace anything in `<angle brackets>` with your own value.

## How changes move through Git

Most commands move changes between four places:

```mermaid
flowchart LR
    W[Working directory<br/>files you edit] -->|git add| S[Staging area<br/>changes chosen for the next commit]
    S -->|git commit| L[Local repository<br/>history on your computer]
    L -->|git push| R[Remote repository<br/>the copy on GitHub]
    R -->|git pull| W
```

The **staging area** is like a box you are packing: `git add` puts changes in, and `git commit` seals and labels the box. This lets you edit five files but commit only the two that belong together.

`git pull` updates your local repository as well as your working directory.

## Project setup

| Command | What it does |
| --- | --- |
| `git init` | Start a new repository in your current folder |
| `git clone <url>` | Copy an existing project from a remote server (like GitHub) to your computer |
| `git config --global user.name "Name"` | Set your name for commit history |
| `git config --global user.email "email@example.com"` | Set your email for commit history |

## Daily workflow

| Command | What it does |
| --- | --- |
| `git status` | See which files are modified, staged, or untracked (new to Git) |
| `git add <file>` | Stage a specific file for your next commit |
| `git add .` | Stage all changed files in the current directory and its subfolders |
| `git commit -m "message"` | Save your staged changes as a snapshot in history |
| `git log` | View a list of previous commits, newest first |

## Branching and merging

A **branch** is a separate line of commits. It lets you work on a feature without affecting `main` until the feature is ready.

| Command | What it does |
| --- | --- |
| `git branch` | List all local branches; the current one is marked with an asterisk |
| `git checkout -b <name>` | Create a new branch and switch to it immediately |
| `git switch -c <name>` | The same, using the newer `git switch` command |
| `git switch <name>` | Move from your current branch to a different one (modern alternative to `git checkout <name>`) |
| `git merge <name>` | Join the history of another branch into your current one |

For example, to build a feature on its own branch and then bring it into `main`:

```bash
git switch -c add-search
# ...edit files...
git add .
git commit -m "Add search box"
git switch main
git merge add-search
```

The merge goes **into the branch you are on**, which is why you switch to `main` first.

## Remote synchronization

A **remote** is a copy of the repository on another server, such as GitHub.

| Command | What it does |
| --- | --- |
| `git pull` | Fetch updates from the remote server and merge them into your local branch |
| `git push` | Upload your local commits to the remote repository |
| `git fetch` | Download changes from the remote, but do not merge them yet |

`git pull` is `git fetch` followed by a merge (or a rebase, if you have configured one). Use `git fetch` alone when you want to look at incoming changes before they touch your files.

## Undoing and stashing

| Command | What it does |
| --- | --- |
| `git stash` | Temporarily hide your uncommitted changes to get a clean directory |
| `git stash pop` | Bring back the most recently stashed changes |
| `git reset <file>` | Unstage a file while keeping your changes in the directory |
| `git revert <sha>` | Create a new commit that "undoes" a previous one safely |

`<sha>` is the commit's ID, shown by `git log`. `git stash` leaves untracked files alone unless you add `-u`.

`git revert` is safe for commits you have already pushed because it adds to the history instead of rewriting it. Other people's copies stay compatible with yours.
