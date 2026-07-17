# Remote Repository

## What is a Remote Repository?

A Remote Repository is a repository stored on a remote server, such as GitHub, GitLab, or Bitbucket.

It allows developers to share their code, collaborate with others, and keep a backup of their project online.

---

## Why do we use a Remote Repository?

A Local Repository exists only on your computer.

If you want to:
- Share your project with others
- Collaborate with a team
- Back up your code online
- Access your project from another computer

you need a Remote Repository.

---

## Local Repository vs Remote Repository

|          Local Repository               |                    Remote Repository                    |
|-----------------------------------------|---------------------------------------------------------|
| Stored on your computer                 | Stored on a remote server (GitHub, GitLab, etc.)        |
| Used for local development              | Used for collaboration and backup                       |
| Does not require an internet connection | Usually requires an internet connection                 |

---

## Basic Workflow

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

When another developer makes changes:

```text
Remote Repository
        │
   git pull
        ▼
Local Repository
```

---

## Example

After creating a repository on GitHub, you can connect your local repository to it and use:

```bash
git push
```

to upload your commits, and

```bash
git pull
```

to download the latest changes.

---

## Key Points

- A Remote Repository is an online copy of your project.
- It is used for collaboration, sharing, and backup.
- Changes are uploaded using `git push`.
- Changes are downloaded using `git pull`.
- GitHub is one of the most commonly used Remote Repository hosting platforms.

---

## One-Line Memory

**A Remote Repository is an online repository used to store, share, and collaborate on a Git project.**