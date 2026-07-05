# Git Status

## What is Git Status?

`git status` is a Git command used to check the current state of a repository.

It shows the status of files in the Working Directory and the Staging Area, allowing developers to understand what changes have been made before creating a commit.

---

## Why Do We Need Git Status?

While working on a project, files may be created, modified, deleted, or staged.

Before committing changes, it is important to know:

- Which files have been modified.
- Which files are staged for the next commit.
- Which files are still waiting to be staged.
- Whether the working tree is clean.

The `git status` command provides all this information.

---

## How Does Git Status Work?

Git compares the current state of files with the previous snapshot stored in the repository.

If a file has changed, Git detects the change and displays its current state.

For example:

- A modified file that has not been staged appears under **Changes not staged for commit**.
- A staged file appears under **Changes to be committed**.
- If there are no changes, Git displays **Working tree clean**.

---

### How Does Git Detect Changes?

Git detects file changes by comparing hash values.

Whenever a file is modified, Git generates a new hash for its content. Even a single character change produces a completely different hash value.

If the current hash differs from the previously recorded hash, Git recognizes that the file has been modified and reports it in `git status`.

---

### Can a File Appear in Both Sections?

Yes.

A file can appear under both **Changes to be committed** and **Changes not staged for commit** at the same time.

This happens when:

1. The file is added to the Staging Area using `git add`.
2. The same file is modified again before creating a commit.

In this case:

- The staged version appears under **Changes to be committed**.
- The latest unstaged changes appear under **Changes not staged for commit**.

Git treats these as two different states of the same file until the latest changes are staged again.

## Key Points

- `git status` checks the current state of the repository.
- It displays the status of files in the Working Directory and Staging Area.
- It helps developers know what will be included in the next commit.
- Git detects file changes by comparing hash values.

---

## Summary

The `git status` command helps developers understand the current state of a Git repository. It shows modified and staged files, making it easier to manage changes before creating a commit.