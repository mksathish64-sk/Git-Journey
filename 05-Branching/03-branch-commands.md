# Branch Commands

## 1. View All Branches

Displays all available branches in the repository.

### Syntax

```bash
git branch
```

### Example

```bash
git branch
```

### Sample Output

```text
* main
  feature-login
  bug-fix
```

**Explanation**

- `*` indicates the current branch.
- `main` is the current branch.
- `feature-login` and `bug-fix` are existing branches.

---

## 2. Create a New Branch

Creates a new branch from the **current branch**.

### Syntax

```bash
git branch <branch-name>
```

### Example

```bash
git branch feature-payment
```

### Sample Output

This command does not display any output if the branch is created successfully.

To verify the branch, run:

```bash
git branch
```

Output:

```text
* main
  feature-payment
```

> This command creates the branch only. It **does not switch to the new branch**.

---

## 3. Switch to Another Branch

Switches from the current branch to an existing branch.

### Syntax

```bash
git switch <branch-name>
```

### Example

```bash
git switch feature-payment
```

### Sample Output

```text
Switched to branch 'feature-payment'
```

To verify:

```bash
git branch
```

Output:

```text
  main
* feature-payment
```

---

## 4. Create and Switch to a New Branch

Creates a new branch and immediately switches to it.

### Syntax

```bash
git switch -c <branch-name>
```

### Example

```bash
git switch -c feature-profile
```

### Sample Output

```text
Switched to a new branch 'feature-profile'
```

To verify:

```bash
git branch
```

Output:

```text
  main
  feature-payment
* feature-profile
```

> `-c` stands for **create**.

This command is equivalent to:

```bash
git branch feature-profile
git switch feature-profile
```

---

## 5. Switch Using Checkout

Switches from the current branch to another existing branch.

### Syntax

```bash
git checkout <branch-name>
```

### Example

```bash
git checkout main
```

### Sample Output

```text
Switched to branch 'main'
```

To verify:

```bash
git branch
```

Output:

```text
* main
  feature-payment
  feature-profile
```

> `git checkout` is the older command used for switching branches.
>
> `git switch` is the newer and recommended command for branch switching.