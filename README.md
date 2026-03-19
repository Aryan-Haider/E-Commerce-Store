# E-Commerce-Store

A full-featured e-commerce web application.

---

## 🚀 Getting Started

### Prerequisites

- [Git](https://git-scm.com/downloads) installed on your machine
- A GitHub account with access to this repository

---

## 📤 Pushing Your Local Project to This Repository

If you have an existing local project and want to push it to this repository, follow these steps:

### Option 1 – Your local project is **not yet a Git repository**

```bash
# 1. Open a terminal and navigate to your project folder
cd /path/to/your/project

# 2. Initialize a new Git repository
git init

# 3. Add all your files to the staging area
git add .

# 4. Create your first commit
git commit -m "Initial commit"

# 5. Add this GitHub repository as the remote origin
git remote add origin https://github.com/Aryan-Haider/E-Commerce-Store.git

# 6. Rename the default branch to main (if needed)
git branch -M main

# 7. Push your code to GitHub
git push -u origin main
```

### Option 2 – Your local project **already has a Git repository**

```bash
# 1. Open a terminal and navigate to your project folder
cd /path/to/your/project

# 2. Add this GitHub repository as the remote origin
#    (skip if you already have a remote named 'origin')
git remote add origin https://github.com/Aryan-Haider/E-Commerce-Store.git

# 3. Fetch the remote history and merge (if the remote has commits)
git pull origin main --allow-unrelated-histories

# 4. Push your code to GitHub
git push -u origin main
```

### Option 3 – Push to a **new branch** (recommended for collaboration)

```bash
# 1. Create and switch to a new branch
git checkout -b feature/my-new-feature

# 2. Stage and commit your changes
git add .
git commit -m "Add my new feature"

# 3. Push the branch to GitHub
git push -u origin feature/my-new-feature
```

Then open a **Pull Request** on GitHub to merge your branch into `main`.

---

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on how to contribute to this project.

---

## 📄 License

This project is open source. Feel free to use and modify it.