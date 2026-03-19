# Contributing to E-Commerce-Store

Thank you for your interest in contributing! Follow the steps below to push your local project or changes to this repository.

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Setting Up Git](#setting-up-git)
3. [Pushing a Local Project for the First Time](#pushing-a-local-project-for-the-first-time)
4. [Working on an Existing Clone](#working-on-an-existing-clone)
5. [Branching Strategy](#branching-strategy)
6. [Submitting a Pull Request](#submitting-a-pull-request)
7. [Common Git Commands](#common-git-commands)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- **Git** – [Download and install Git](https://git-scm.com/downloads)
- **GitHub account** – [Sign up](https://github.com/join) if you don't have one
- **Repository access** – Make sure you have been granted write access to this repo (or fork it)

Configure Git with your identity (only needed once):

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Setting Up Git

### Authenticate with GitHub

The easiest way is to use **HTTPS** with a Personal Access Token (PAT):

1. Go to **GitHub → Settings → Developer settings → Personal access tokens**
2. Click **Generate new token**, select the `repo` scope, and copy the token
3. Use the token as your password when Git prompts you

Or use **SSH** (recommended for frequent contributors):

```bash
# Generate an SSH key
ssh-keygen -t ed25519 -C "you@example.com"

# Copy the public key to your clipboard
cat ~/.ssh/id_ed25519.pub

# Add it to GitHub: Settings → SSH and GPG keys → New SSH key
```

---

## Pushing a Local Project for the First Time

Use this if you already have project files on your computer that are **not yet tracked by Git**.

```bash
# 1. Navigate to your project folder
cd /path/to/your/project

# 2. Initialize Git
git init

# 3. Stage all files
git add .

# 4. Commit with a descriptive message
git commit -m "Initial commit: add e-commerce project"

# 5. Point to the remote repository
#    HTTPS:
git remote add origin https://github.com/Aryan-Haider/E-Commerce-Store.git
#    SSH:
# git remote add origin git@github.com:Aryan-Haider/E-Commerce-Store.git

# 6. Set main as the default branch
git branch -M main

# 7. Push and set the upstream tracking branch
git push -u origin main
```

After this first push, future pushes only require `git push`.

---

## Working on an Existing Clone

If you have already cloned this repository:

```bash
# Pull the latest changes before starting work
git pull origin main

# Make your changes, then stage them
git add .

# Commit with a clear message
git commit -m "Brief description of what you changed"

# Push your changes
git push
```

---

## Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready code |
| `feature/<name>` | New features (e.g. `feature/shopping-cart`) |
| `fix/<name>` | Bug fixes (e.g. `fix/login-error`) |
| `chore/<name>` | Maintenance tasks (e.g. `chore/update-deps`) |

Create a new branch for every piece of work:

```bash
git checkout -b feature/your-feature-name
```

---

## Submitting a Pull Request

1. Push your branch to GitHub:
   ```bash
   git push -u origin feature/your-feature-name
   ```
2. Open the repository on GitHub: [https://github.com/Aryan-Haider/E-Commerce-Store](https://github.com/Aryan-Haider/E-Commerce-Store)
3. Click **"Compare & pull request"**
4. Fill in a title and description explaining **what** you changed and **why**
5. Click **"Create pull request"**

A maintainer will review your PR and merge it when it's ready.

---

## Common Git Commands

| Command | Description |
|---|---|
| `git status` | Show staged, unstaged, and untracked files |
| `git add <file>` | Stage a specific file |
| `git add .` | Stage all changed files |
| `git commit -m "msg"` | Commit staged changes |
| `git push` | Push commits to the remote |
| `git pull` | Fetch and merge remote changes |
| `git log --oneline` | View compact commit history |
| `git diff` | Show unstaged changes |
| `git stash` | Temporarily save uncommitted changes |
| `git stash pop` | Restore stashed changes |

---

## Troubleshooting

### `remote: Repository not found`
- Double-check the remote URL: `git remote -v`
- Make sure you have access to the repository
- Verify your GitHub credentials

### `error: failed to push some refs`
The remote has commits your local branch doesn't. Run:
```bash
git pull --rebase origin main
git push
```

### `fatal: refusing to merge unrelated histories`
When combining two separate histories:
```bash
git pull origin main --allow-unrelated-histories
```

### Permission denied (publickey)
Your SSH key isn't added to GitHub. Either add your public key to GitHub or switch to HTTPS:
```bash
git remote set-url origin https://github.com/Aryan-Haider/E-Commerce-Store.git
```
