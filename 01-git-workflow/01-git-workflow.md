# Git Workflow

## What is the Git Workflow?

Git follows a step-by-step workflow to manage changes in a project. Before a change becomes part of the project history, it passes through different stages.

The workflow consists of:

1. Working Directory
2. Staging Area
3. Local Repository
4. Remote Repository

---

## Why Do We Need This Workflow?

Git does not commit changes directly from the Working Directory. Instead, it uses a Staging Area to let developers choose which changes should be included in the next commit.

This makes commits more organized and prevents unwanted changes from being recorded.

---

## How Does the Git Workflow Work?

### 1. Working Directory

The Working Directory is the folder where we currently work on our project. Any new file, modified file, or deleted file first appears here.

---

### 2. Staging Area

The Staging Area is a temporary area where selected changes are prepared for the next commit.

Only the files added using the `git add` command are moved to the Staging Area.

---

### 3. Local Repository

When we create a commit, Git stores a snapshot of the staged changes in the Local Repository.

The Local Repository is stored inside the hidden `.git` folder on our computer.

---

### 4. Remote Repository

The Remote Repository is an online copy of the Local Repository, usually hosted on GitHub.

After committing changes locally, we can upload them to the Remote Repository using the `git push` command.

---

## Workflow Summary

    +-----------+             +----------+              +-----------+              +-----------+
    | working   | ----------> | staging  | -----------> | local     | -----------> | remote    |
    | directory |  (git add)  |   Area   | (git commit) | repository|  (git push)  | repository|
    +-----------+             +----------+              +-----------+              +-----------+

---

## Key Points

- Changes are first made in the Working Directory.
- `git add` moves selected changes to the Staging Area.
- `git commit` saves the staged changes in the Local Repository.
- `git push` uploads commits to the Remote Repository.
- Git uses this workflow to keep project history clean and organized.

---

## Summary

Git manages changes through a structured workflow. Every change starts in the Working Directory, moves to the Staging Area, is committed to the Local Repository, and can finally be pushed to a Remote Repository such as GitHub.