# `git log`

## What is `git log`?

`git log` is used to view the **commit history** of a Git repository.

It displays all the commits made in the current branch, starting from the **latest commit**.

---

## Why Do We Need `git log`?

Whenever we create a commit using:

```bash
git commit -m "Commit Message"
```

the commit is stored in the **Local Repository**.

To view these saved commits and their details, we use:

```bash
git log
```

---

## Syntax

```bash
git log
```

---

## Example

Create a few commits:

```bash
git commit -m "Initial Commit"

git commit -m "Added Login Page"

git commit -m "Fixed Login Bug"
```

Now run:

```bash
git log
```

Example Output:

```text
commit 9f3a8c2b1a4...

Author: Sathish

Date: Tue Jul 29

    Fixed Login Bug

commit 5ab27d1f3d6...

Author: Sathish

Date: Tue Jul 29

    Added Login Page

commit 12bc8de7f91...

Author: Sathish

Date: Mon Jul 28

    Initial Commit
```

---

## Information Displayed by `git log`

For each commit, Git displays:

- Commit Hash (Unique Identifier)
- Author
- Date and Time
- Commit Message

---

## What is a Commit Hash?

Every commit has a unique identifier called the **Commit Hash**.

Example:

```text
9f3a8c2b1a4...
```

This hash uniquely identifies a commit and is used in many Git commands such as:

- `git checkout`
- `git reset`
- `git revert`
- `git cherry-pick`

---

## Commit Order

`git log` displays commits in the following order:

```text
Latest Commit
↓

Previous Commit
↓

First Commit
```

The most recent commit is shown first.

---

## Important Note

`git log` displays the commit history of the **current Git repository**.

It does **not** show commits from other repositories on your computer.

By default, it shows the commits that belong to the **current branch**.

---

## Why Does `git log` Sometimes Show Fewer Commits?

Possible reasons:

- You are inside a different Git repository.
- You are currently on a different branch.
- The repository was newly created.
- The commit history was modified using commands like `git reset` or `git rebase`.

---

## Uses of `git log`

- View commit history.
- Check commit messages.
- Find commit hashes.
- View the author and date of each commit.
- Understand the history of the project.

---

## Key Points

- `git log` displays the commit history.
- Commits are displayed from newest to oldest.
- Each commit has a unique commit hash.
- By default, it shows the history of the current branch in the current repository.

---

## One-Line Memory

**`git log` is used to display the commit history of the current Git repository, showing the latest commit first.**