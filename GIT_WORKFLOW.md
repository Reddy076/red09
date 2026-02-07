# Git Team Workflow Guide

This guide outlines the standard Git workflow for team collaboration. The goal is to ensure that code is reviewed and tested before being merged into the main branch.

## Phase 0: Project Initialization (One Time Only)
**IMPORTANT:** This step is done **only once** by one team member to set up the repository. If `main` branch already exists, skip to Step 1.

1.  **Initialize and Commit**:
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    ```

2.  **Connect to Remote and Push**:
    ```bash
    # Rename default branch to main
    git branch -M main
    
    # Add the remote repository (if not already added)
    git remote add origin https://github.com/Reddy076/red09.git
    
    # Push the initial code to main
    git push -u origin main
    ```
*Once this is done, everyone else (and you for future tasks) follows the workflow below.*

## Core Principles
1. **Never commit directly to `main` (or `master`)**.
2. **Create a new branch for every feature or bug fix**.
3. **Push your branch to GitHub and create a Pull Request (PR)**.
4. **Review and Merge on GitHub**.
5. **Pull the latest changes to your local machine**.

## Step-by-Step Workflow

### 1. Start with the Latest Code
Before starting any new work, make sure your local `main` branch is up to date.

```bash
# Switch to the main branch
git checkout main

# Pull the latest changes from the remote repository
git pull origin main
```

### 2. Create a Feature Branch
Create a new branch for your specific task. Use a descriptive name.

**Naming Convention Examples:**
- `feature/login-page`
- `bugfix/fix-header-alignment`
- `param/add-user-api`

```bash
# Create and switch to a new branch
git checkout -b feature/your-feature-name
```
*(The `-b` flag tells Git to create the branch. If it already exists, use `git checkout feature/your-feature-name` without `-b`)*

### 3. Do Your Work
Make your code changes in your files.

### 4. Stage and Commit Changes
Once you have saved your changes, you need to stage and commit them.

```bash
# Check which files have changed
git status

# Stage all changes (or specify files like: git add filename.txt)
git add .

# Commit with a meaningful message
git commit -m "Implement login page layout"
```

### 5. Push Your Branch to Remote
Push your feature branch to the remote repository (GitHub) so others can see it.

```bash
# Push the branch to origin
git push -u origin feature/your-feature-name
```
*(The `-u` flag links your local branch to the remote one, so next time you can just type `git push`)*

### 6. Create a Pull Request (PR)
1. Go to your repository on GitHub: [https://github.com/Reddy076/red09](https://github.com/Reddy076/red09)
2. You will usually see a "Compare & pull request" button for your recently pushed branch.
3. Click it, write a description of your changes, and request a review from teammates.
4. **Wait for approval**. Once approved, merge it into `main` using the GitHub UI.

### 7. Clean Up and Sync
After your branch is merged into `main` on GitHub:

```bash
# Switch back to main
git checkout main

# Pull the new changes (including your merged work)
git pull origin main

# (Optional) Delete your local feature branch since it's now in main
git branch -d feature/your-feature-name
```

---

## Cheat Sheet

| Action | Command |
| :--- | :--- |
| **Update Main** | `git checkout main` -> `git pull origin main` |
| **New Branch** | `git checkout -b branch-name` |
| **Check Status** | `git status` |
| **Save Changes** | `git add .` -> `git commit -m "message"` |
| **Upload Branch** | `git push -u origin branch-name` |
