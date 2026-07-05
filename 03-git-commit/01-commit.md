## What is a Commit?

A commit is a snapshot of a project at a specific point in time.

When a commit is created, Git records the current state of the project and stores it in the Local Repository. Each commit represents a milestone in the project's history.

---

## Why Do We Need Commits?

Commits help developers save the progress of a project in a structured way.

They make it possible to:

- Keep a record of project changes.
- Return to a previous state if required.
- Understand how the project has evolved over time.

---

## How Does a Commit Work?

Before creating a commit, the required changes are added to the Staging Area using the `git add` command.

When `git commit` is executed, Git creates a new snapshot of the project.

Git does not copy the entire project for every commit. Instead, it stores only the changes introduced in the new commit while reusing the unchanged data from previous commits.

---

## Key Points

- A commit is a snapshot of a project.
- Each commit records the project's state at that moment.
- Commits are stored in the Local Repository.
- Git stores only the changes instead of copying the entire project for every commit.

---

## Summary

A commit records the current state of a project as a snapshot. It helps developers maintain project history efficiently without duplicating the entire project for every commit.