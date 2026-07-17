# Merge

## What is Merge?

Merge is the process of combining changes from one branch into another branch.

It is commonly used when a feature is completed in a separate branch and needs to be added to the main branch.

---

## Why do we use Merge?

Instead of developing everything directly in the `main` branch, we create separate branches for different features or bug fixes.

After completing the work and verifying that everything is correct, we merge that branch into the `main` branch.

This keeps the main branch stable while allowing independent development.

---

## Merge Workflow

```text
main
 │
 ├───────────────┐
 │               │
 │         feature-login
 │               │
 │        (Develop Feature)
 │               │
 └────── Merge ◄─┘
 │
 ▼
main (Updated)
```

---

## Basic Steps

1. Create a new branch from `main`.
2. Switch to the new branch.
3. Make changes and commit them.
4. Switch back to the `main` branch.
5. Merge the feature branch into `main`.
6. Push the updated `main` branch to the remote repository.

---

## Example

```bash
git switch main
git merge feature-login
```

This command merges the changes from the `feature-login` branch into the current branch (`main`).

---

## Key Points

- Merge combines the history of two branches.
- Always merge into the branch that is currently checked out.
- The source branch is not deleted after merging.
- After a successful merge, both branches contain the merged history.
- The feature branch can be deleted later if it is no longer needed.

---

## One-Line Memory

**Merge combines the changes from one branch into another branch while preserving the project history.**