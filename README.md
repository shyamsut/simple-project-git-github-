# DevOps Git & GitHub Workflow Project

## 📌 Overview
This project demonstrates **Version Control Best Practices** using **Git** and **GitHub** for a DevOps workflow.  
The objective was to simulate a real-world collaborative environment — managing branches, making changes via features, resolving merge conflicts, and tagging releases.

---

## 🎯 Objective
- Learn and apply **Git best practices** in a DevOps context.
- Work with **branches** (`main`, `dev`, `feature/*`).
- Use **Pull Requests** for code review & merging.
- Handle **merge conflicts** and resolve them cleanly.
- Tag versions for releases.

---

## 🛠 Tools & Technologies
- **Git** – Distributed version control system.
- **GitHub** – Remote repository hosting.
- **Ubuntu 22.04** – Local development environment.
- **Markdown** – For documentation.

---

## 📂 Repository Structure
devops-practice/
├── index.html
├── contact.html
├── README.md
├── .gitignore
└── tasks/
└── TASK-4.md

---

## 🚀 Step-by-Step Process

### 1️⃣ Initialize Local Repository
mkdir devops-practice
cd devops-practice
git init
Created README.md, .gitignore, and a basic index.html.

2️⃣ Connect to GitHub
Created a new GitHub repository: devops-practice

Linked remote:

git remote add origin git@github.com:<username>/devops-practice.git
git branch -M main
git push -u origin main
3️⃣ Branching Strategy
main → Production-ready code

dev → Integration branch

feature/ → Temporary branches for specific features

Example:

git checkout -b dev
git push -u origin dev
4️⃣ Feature Development
Created feature branch:

git checkout -b feature/update-homepage dev
Updated homepage content (index.html)

Added contact.html page

Commit and push:


git add .
git commit -m "feat: update homepage and add contact page"
git push -u origin feature/update-homepage
5️⃣ Pull Request Workflow
Opened PR: feature/update-homepage → dev

Code reviewed and Squash Merged into dev

Kept commit history clean.

6️⃣ Merge Conflict Resolution
Simulated conflict:

Changed same line in README.md on both dev and feature/conflict-test.

On merge attempt, GitHub flagged a conflict.

Resolved locally:

git fetch origin
git merge origin/dev
# Edited file to resolve conflict
git add README.md
git commit -m "fix: resolve merge conflict"
git push
PR merged after resolution.

7️⃣ Release to main
Once dev was stable:


git checkout main
git merge --no-ff dev
git push origin main
8️⃣ Tagging Release

git tag -a v1.0.0 -m "Initial stable release"
git push origin v1.0.0
📜 Git Log Example

git log --oneline --graph --all
Output:
* a12b4c3 (HEAD -> main, tag: v1.0.0, origin/main) Merge branch 'dev'
* 5d3f6b2 (origin/dev, dev) feat: update homepage and add contact page
* 8a9b123 chore: initial project setup (README, index.html, .gitignore)
