# CP-II-Project
## Team Collaboration Guide – Git & GitHub

Welcome to the CP-II-Project team!

This document explains how every team member can set up the project, create or switch branches, write code, commit changes, push code to GitHub, and merge their work into the main branch.

---

# 1. Required Software

Every team member must install:

1. Visual Studio Code
   https://code.visualstudio.com/

2. Git
   https://git-scm.com/downloads

3. GitHub Account
   https://github.com/

After installing Git, restart VS Code and check:

```bash
git --version
```

If a Git version appears, Git is installed successfully.

---

# 2. Configure Git (First Time Only)

Open VS Code Terminal (`Ctrl + ~`).

Set your Git username:

```bash
git config --global user.name "Your Name"
```

Set your GitHub email:

```bash
git config --global user.email "your-email@gmail.com"
```

Verify configuration:

```bash
git config --global --list
```

You only need to do this once on your computer.

---

# 3. Clone the Project (New Team Members)

Every new member must clone the project to their laptop.

Step 1: Open VS Code.

Step 2: Open Terminal.

Step 3: Run:

```bash
git clone https://github.com/patelhet9126/CP-II-Project.git
```

Step 4: Open the project folder:

```bash
cd CP-II-Project
```

Step 5: Open the project in VS Code:

```bash
code .
```

Now the complete project is available on your laptop.

**Important:** If the repository is private, the project owner must invite you as a collaborator. Accept the invitation and authenticate with GitHub before cloning.

---

# 4. Understand Project Branches

We use separate branches so team members can work independently.

| Branch | Responsibility |
|---|---|
| main | Final integrated project |
| frontend | Frontend development |
| backend | Backend development |
| ai | AI development |

**Important:** Never directly push unfinished work to the main branch.

---

# 5. How to Create a New Branch (Project Owner)

Only create a branch if it does not already exist.

First, switch to main:

```bash
git switch main
```

Get the latest project:

```bash
git pull origin main
```

Create a new AI branch:

```bash
git switch -c ai
```

Upload the new branch to GitHub:

```bash
git push -u origin ai
```

Now the AI branch is available on GitHub.

The same process can be used for other new branches:

```bash
git switch main
git pull origin main
git switch -c frontend
git push -u origin frontend
```

For a new backend branch:

```bash
git switch main
git pull origin main
git switch -c backend
git push -u origin backend
```

**Note:** Do not recreate branches that already exist on GitHub.

---

# 6. How to Switch to Your Assigned Branch

After cloning the project, every member must switch to their assigned branch.

First, get the latest branch information:

```bash
git fetch origin
```

For Frontend member:

```bash
git switch --track origin/frontend
```

For Backend member:

```bash
git switch --track origin/backend
```

For AI member:

```bash
git switch --track origin/ai
```

If the local branch already exists, simply use:

```bash
git switch ai
```

Replace `ai` with your assigned branch name.

Check your current branch:

```bash
git branch
```

The asterisk (*) indicates your active branch.

---

# 7. Daily Development Workflow

Follow these steps every time you start working.

### Step 1: Switch to your branch

Example for AI member:

```bash
git switch ai
```

### Step 2: Get the latest changes from your branch

```bash
git pull
```

### Step 3: Write or modify your code

Work only on your assigned module and save your files.

### Step 4: Check modified files

```bash
git status
```

### Step 5: Add your changes

```bash
git add .
```

### Step 6: Commit your changes

```bash
git commit -m "Completed AI module"
```

Use a meaningful commit message describing your work.

Examples:

```bash
git commit -m "Updated frontend dashboard"
```

```bash
git commit -m "Added backend API"
```

```bash
git commit -m "Implemented AI model"
```

### Step 7: Push your changes to GitHub

```bash
git push
```

If it is your first push to a newly created branch:

```bash
git push -u origin ai
```

Replace `ai` with your branch name.

Your changes are now available on GitHub.

---

# 8. How to See Other Members' Changes

If you want to see another member's latest work:

First, get updated branch information:

```bash
git fetch origin
```

To switch to the backend branch:

```bash
git switch backend
```

Get the latest backend changes:

```bash
git pull origin backend
```

Now you can see the latest committed and pushed backend files.

Similarly, you can switch to:

```bash
git switch frontend
```

```bash
git switch ai
```

**Important:** GitHub only receives changes after a member commits and pushes them. Uncommitted local changes are not available to other members.

---

# 9. How to Create a Pull Request

When your assigned work is completed, submit it for review.

Step 1: Open the GitHub repository:

https://github.com/patelhet9126/CP-II-Project

Step 2: Open the Pull Requests tab.

Step 3: Click New Pull Request.

Step 4: Select the branches:

- Base: main
- Compare: your assigned branch (frontend/backend/ai)

Step 5: Add a meaningful title.

Examples:

- Frontend Development
- Backend Development
- AI Module Development

Step 6: Write a short description of your completed work.

Step 7: Click Create Pull Request.

Step 8: The project owner reviews the changes.

Step 9: After approval, click Merge Pull Request and Confirm Merge.

Now your changes are included in the main branch.

**Important:** Always review the Files Changed tab before merging.

---

# 10. How to Get the Final Updated Project

After all team members' Pull Requests have been merged, update your local main branch.

Run:

```bash
git switch main
```

```bash
git pull origin main
```

Now your local project contains all changes merged into main.

This is the final integrated project.

---

# 11. How to Update Your Working Branch With Latest Main Changes

Sometimes another team member merges new code into main while you are working on your own branch.

To get those changes:

```bash
git fetch origin
```

Switch to your working branch:

```bash
git switch ai
```

Merge the latest main changes into your branch:

```bash
git merge origin/main
```

If there are merge conflicts, resolve them in VS Code, save the files, and then:

```bash
git add .
git commit -m "Merge latest main changes"
git push
```

Replace `ai` with your own branch.

---

# 12. Important Git Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `git clone URL` | Download project |
| `git status` | Check file changes |
| `git branch` | Show local branches |
| `git branch -a` | Show local and remote branches |
| `git fetch origin` | Get latest remote information |
| `git switch main` | Switch to main |
| `git switch ai` | Switch to AI |
| `git pull` | Download and integrate latest changes |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save changes locally |
| `git push` | Upload commits to GitHub |
| `git merge origin/main` | Merge latest main into current branch |

---

# 13. Team Rules and Best Practices

1. Every member must work on their assigned branch.
2. Do not push unfinished code directly to main.
3. Always run `git pull` before starting daily work.
4. Commit changes with meaningful messages.
5. Push your completed commits to GitHub regularly.
6. Create a Pull Request when your module is ready.
7. Review changes before merging.
8. Never upload passwords, API keys, tokens, or private `.env` files.
9. Do not use `git push --force` without project owner approval.
10. Communicate with team members before modifying shared files.

---

# 14. Complete Team Workflow

```text
              GitHub Repository
                      |
                      |
                  Clone Project
                      |
                      |
                Switch Branch
                      |
          +-----------+-----------+
          |           |           |
       Frontend     Backend       AI
          |           |           |
       Develop      Develop     Develop
          |           |           |
       Git Add      Git Add     Git Add
          |           |           |
       Commit       Commit      Commit
          |           |           |
       Push         Push        Push
          |           |           |
          +-----------+-----------+
                      |
                Pull Requests
                      |
                 Code Review
                      |
                Merge into Main
                      |
                      |
              Final Integrated
                   Project
```

**Remember:**

- Clone = Download the project.
- Branch = Work independently.
- Add = Prepare changes.
- Commit = Save changes locally.
- Push = Upload changes to GitHub.
- Pull = Get and integrate remote changes.
- Pull Request = Request to merge your code.
- Merge = Combine changes into another branch.

---

## Repository Information

**Project Name:** CP-II-Project

**GitHub Repository:**
https://github.com/patelhet9126/CP-II-Project

**Default Branch:** main

**Development Branches:** frontend, backend, ai

**Project Owner:** Repository Owner

Happy Coding! 🚀


<img width="860" height="425" alt="Screenshot 2026-12-16 173852" src="https://github.com/user-attachments/assets/5d820de0-d475-47c0-8eb2-d438938ab74b" />




**AFTER ALL CHNAGES MAKE SURE YOU RUN THIS**

git add README.md
git commit -m "Added team collaboration guide"
git push origin main


