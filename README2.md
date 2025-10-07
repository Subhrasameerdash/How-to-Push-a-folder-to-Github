# How to Push an Existing Project to GitHub

This guide provides a comprehensive step-by-step walkthrough for pushing an existing local project to a new repository on GitHub.

## Step-by-Step Guide

These commands should be run in your project's root directory.

### Step 1: Initialize and Commit Your Local Project

First, prepare your local project folder for Git. If your project is already a Git repository, you can skip `git init`.

```powershell
# 1. Initialize a Git repository (if you haven't already)
git init

# 2. Set your Git identity globally (only needs to be done once per machine)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 3. Stage all your files for the first commit
git add .

# 4. Save the files into your local repository history
git commit -m "Initial commit"
```

### Step 2: Check Your Remote Configuration

Before adding a new remote, check if one is already configured.

```powershell
# See what remote repositories, if any, are configured
git remote -v
```

- If this command shows an `origin` URL, proceed to **Step 3**.
- If this command shows nothing, proceed to **Step 4**.

### Step 3: Verify or Update an Existing Remote

If a remote named `origin` already exists, make sure it points to the correct repository.

```powershell
# 1. Open the configured URL in a browser to see if it's correct
# (Replace the URL with the one you saw from 'git remote -v')
Start-Process "https://github.com/Subhrasameerdash/Path-finding-game-using-A-algo.git"

# 2. If the URL is wrong or the repository doesn't exist, update it
git remote set-url origin https://github.com/Subhrasameerdash/Path-finding-game-using-A-algo.git
```

After this, skip to **Step 5**.

### Step 4: Create and Link a New GitHub Repository

If you don't have a remote repository yet, you need to create one on GitHub.

#### Method A: Using GitHub CLI (Fastest)

This is the recommended method if you have the [GitHub CLI](https://cli.github.com/) installed. It creates the repo and pushes your code in one go.

```powershell
# 1. Log in to your GitHub account
gh auth login

# 2. Create the repository on GitHub and push your existing code
gh repo create Subhrasameerdash/Path-finding-game-using-A-algo --public --source=. --remote=origin --push
```

If you use this method, you are done! Your code is now on GitHub.

#### Method B: Using the Web Browser

1.  Go to [github.com/new](https://github.com/new).
2.  Set the "Repository name" to `Path-finding-game-using-A-algo`.
3.  Ensure it is **Public**.
4.  **Important**: Do **not** check the box to "Add a README file," "Add .gitignore," or "Choose a license," because your project already has these files.
5.  Click **Create repository**.
6.  Copy the repository URL and link it to your local project:

```powershell
git remote add origin https://github.com/Subhrasameerdash/Path-finding-game-using-A-algo.git
```

### Step 5: Push Your Code

Finally, upload your code to the `origin` remote on GitHub.

```powershell
# 1. Configure Git to use the Windows Credential Manager for easy logins
git config --global credential.helper manager-core

# 2. Push your 'main' branch to 'origin' and set it as the default for future pushes
git push -u origin main
```

This command will prompt you to log in to GitHub if you haven't already. After this, your project will be live on your GitHub profile.
