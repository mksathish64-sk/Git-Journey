# Basic Git Commands

This document contains the most commonly used Git commands with simple meaning and syntax.

---

## 1. git init

Initializes a new Git repository in the current folder.

### Syntax
```bash
git init
```

### Example
```bash
git init
```

---

## 2. git status

Shows the current state of the working directory and staging area.

### Syntax
```bash
git status
```

### Example
```bash
git status
```

---

## 3. git add

Moves changes from Working Directory to Staging Area.

### Syntax
```bash
git add <file-name>
```

### Example
```bash
git add README.md
```

---

## 4. git commit

Saves staged changes as a snapshot in the local repository.

### Syntax
```bash
git commit -m "commit message"
```

### Example
```bash
git commit -m "first commit"
```

---

## 5. git push

Uploads local commits to remote repository (GitHub).

### Syntax
```bash
git push origin main
```

### Example
```bash
git push origin main
```

---

---

## 6. Upstream

Connects a local branch to its corresponding remote branch so that future `git push` and `git pull` commands can be used without specifying the remote and branch name every time.

### Syntax

```bash
git push -u <remote-name> <branch-name>
```

### Example

```bash
git push -u origin main
```

After setting the upstream, you can simply use:

```bash
git push
```

and

```bash
git pull
```

instead of:

```bash
git push origin main
```

or

```bash
git pull origin main
```

---

## 7. git pull

Fetches and updates local repository with changes from remote repository.

### Syntax
```bash
git pull origin main
```

### Example
```bash
git pull origin main
```

---

## 8. git checkout

Used to switch between branches or restore files.

### Syntax
```bash
git checkout <branch-name>
```

### Example
```bash
git checkout main
```

---

## 9. git branch

Creates, lists, or deletes branches.

### Syntax
```bash
git branch
```

### Example
```bash
git branch feature-login
```

---

## 10. git merge

Combines changes from one branch into another branch.

### Syntax
```bash
git merge <branch-name>
```

### Example
```bash
git merge feature-login
```

---

## Summary

These are the basic Git commands used in daily development workflow for version control, collaboration, and project management.
