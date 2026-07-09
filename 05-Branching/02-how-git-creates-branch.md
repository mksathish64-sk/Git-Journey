# How Git Creates a Branch

## Does Git Copy the Entire Project?

No.

When a new branch is created, Git does not create a copy of the entire project.

Instead, Git creates a new pointer that points to the current commit.

---

## Initial State

Initially,

- The `main` branch points to the latest commit.
- The newly created branch also points to the same commit.

Both branches point to the same commit.

---

## After Switching

When we switch to the new branch, `HEAD` points to the current branch.

Any new changes made in that branch create a new commit.

The new branch moves to the new commit, while the `main` branch continues to point to the previous commit.

This is why changes made in one branch do not affect the `main` branch until they are merged.

---

## Summary

Git creates a branch by creating a new pointer to the current commit instead of copying the entire project.