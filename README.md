# Git and GitHub Guide

A practical guide to using Git and GitHub: tracking changes, releasing versions, automating work, hosting a website, and publishing packages.

## What are Git and GitHub?

You have probably seen a folder like this:

```text
report.docx
report-v2.docx
report-final.docx
report-final-REALLY-final.docx
```

Each copy is an attempt to keep an old version safe. It is hard to tell what changed between copies, and harder still to combine edits from two people.

**Git** is a **version control system**: a tool that records the history of a folder. You keep one copy of each file, and save a snapshot, called a **commit**, whenever you reach a point worth keeping:

```text
report.docx

History:
  a1b2c3d  Add first draft
  e4f5a6b  Rewrite introduction
  c7d8e9f  Fix figures in section 2
```

Every commit records what changed, who changed it, when, and why. You can compare any two commits or return to an earlier one.

**GitHub** is a website that hosts Git repositories and adds tools for working on them together. A **repository** (or repo) is a project folder plus its Git history.

| | Git | GitHub |
| --- | --- | --- |
| What it is | A program on your computer | An online service |
| What it does | Records history, creates branches, merges work | Stores a shared copy, and adds pull requests, releases, automation, and hosting |
| Works offline | Yes | No |

They are separate: you can use Git without GitHub, and other services also host Git repositories.

### Why were they created?

Linus Torvalds created Git in 2005 for the Linux kernel, after the project lost free use of the version control tool it had relied on. Thousands of people contributed to Linux, so Git had to be fast and **distributed**: each person has the full history, not just the latest files. GitHub launched in 2008 to make sharing Git repositories and reviewing each other's changes easier.

## A first example

This creates a repository, saves one file in it, and shows the history:

```bash
mkdir my-project
cd my-project
git init
echo "# My Project" > README.md
git add README.md
git commit -m "Add README"
git log --oneline
# a1b2c3d (HEAD -> main) Add README
```

Your commit ID will differ, and your first branch may be called `master`, depending on your Git settings.

1. `git init` turns the folder into a repository.
2. `git add` **stages** the file, which means choosing it for the next commit.
3. `git commit` saves the staged changes, with a message explaining them.
4. `git log` lists the commits.

If Git asks who you are when you commit, set your name and email first, as shown in [Common Git Commands](docs/01-Common-Git-Commands.md#project-setup).

So far, everything is on your computer. To put it on GitHub, create an empty repository there, then connect it and **push** (upload) your commits:

```bash
git remote add origin https://github.com/YOUR-USERNAME/my-project.git
git push -u origin HEAD
```

`origin` is the usual name for the GitHub copy. `HEAD` means the branch you are on, and `-u` remembers the connection, so later you can just run `git push`.

## Guides

Start with page 1. After that, read whichever page fits what you want to do.

| Page | What it covers |
| --- | --- |
| 1. [Common Git Commands](docs/01-Common-Git-Commands.md) | Set up a repository, manage changes, and work with branches and remotes |
| 2. [GitHub Releases](docs/02-GitHub-Releases.md) | Tag versions, prepare release notes, and publish downloadable assets |
| 3. [GitHub Actions](docs/03-GitHub-Actions.md) | Create workflows for builds, tests, and other automated tasks |
| 4. [GitHub Pages](docs/04-GitHub-Pages.md) | Host a website for free from a repository, and use your own domain |

The last two pages are optional, for when you want to share a library with other projects:

| Page | What it covers |
| --- | --- |
| 5. [Package Development and Publishing](docs/05-Package-Publishing.md) | Deliver C#, JS/TS, C/C++, Python, Go, and Rust packages through GitHub Packages, the repo, or release assets |
| 6. [Publishing a NuGet Package to GitHub](docs/06-Publishing-a-NuGet-Package.md) | A screenshot walkthrough for configuring and publishing C# packages to GitHub Packages |
