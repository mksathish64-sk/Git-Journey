# Push

## What is Push?

`git push` is used to upload commits from the **Local Repository** to the **Remote Repository**.

It allows us to share our committed changes with others and keep the remote repository up to date.

---

## Why do we use Push?

When we create a commit, it is saved only in the **Local Repository**.

Other developers cannot see those commits until we upload them to the Remote Repository.

To upload those commits, we use `git push`.

---

## Workflow

```text
Working Directory
        │
        ▼
Staging Area
        │
        ▼
Local Repository
        │
    git push
        ▼
Remote Repository
```

---

## Syntax

```bash
git push <remote-name> <branch-name>
```

---

## Example

```bash
git push origin main
```

Here,

- `origin` → Remote Repository
- `main` → Branch to upload

This command uploads the commits from the local `main` branch to the remote `main` branch.

---

## After Setting Upstream

If the upstream is already configured, you can simply use:

```bash
git push
```

Git automatically knows which remote repository and branch to push to.

---

## Important Points

- `git push` uploads only committed changes.
- Uncommitted changes are not uploaded.
- The Remote Repository is updated only after a successful push.
- An internet connection is usually required.

---

## Common Mistakes

### Mistake 1

Thinking `git commit` uploads code to GitHub.

Wrong.

`git commit` saves changes only in the Local Repository.

`git push` uploads those commits to the Remote Repository.

---

### Mistake 2

Trying to push changes without committing.

Only committed changes can be pushed.

---

## One-Line Memory

**`git push` uploads committed changes from the Local Repository to the Remote Repository.**