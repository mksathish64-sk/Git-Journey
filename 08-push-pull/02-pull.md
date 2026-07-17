# Pull

## What is Pull?

`git pull` is used to download the latest changes from the **Remote Repository** and update the **Local Repository**.

It helps keep your local project up to date with the remote repository.

---

## Why do we use Pull?

When working in a team, other developers may push new commits to the Remote Repository.

Your Local Repository will not automatically receive those changes.

To download and update your local project with the latest changes, we use `git pull`.

---

## Workflow

```text
Remote Repository
        │
    git pull
        ▼
Local Repository
```

---

## Syntax

```bash
git pull <remote-name> <branch-name>
```

---

## Example

```bash
git pull origin main
```

Here,

- `origin` → Remote Repository
- `main` → Branch from which changes are downloaded

This command downloads the latest commits from the remote `main` branch and updates the local `main` branch.

---

## After Setting Upstream

If the upstream is already configured, you can simply use:

```bash
git pull
```

Git automatically knows which remote repository and branch to pull from.

---

## What Happens Internally?

`git pull` performs two operations:

1. `git fetch` – Downloads the latest changes from the Remote Repository.
2. `git merge` – Merges those downloaded changes into the current local branch.

So,

```text
git pull
      =
git fetch
      +
git merge
```

---

## Important Points

- `git pull` updates your Local Repository with the latest changes from the Remote Repository.
- It is commonly used before starting new work to ensure you have the latest version of the project.
- If there are conflicting changes, Git may ask you to resolve merge conflicts.

---

## Common Mistakes

### Mistake 1

Thinking `git pull` only downloads changes.

Wrong.

It downloads the changes **and** merges them into the current branch.

---

### Mistake 2

Thinking local changes are automatically uploaded after `git pull`.

Wrong.

`git pull` only downloads changes.

To upload your own commits, use `git push`.

---

## One-Line Memory

**`git pull` downloads the latest changes from the Remote Repository and updates the current Local Repository.**