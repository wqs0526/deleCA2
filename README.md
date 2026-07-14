# GitHub Collaboration Guide

This guide explains how to work together on this GitHub project using **GitHub**, **Git**, and **Visual Studio Code**.

> Replace the sample repository URL and branch names with the actual ones used in this project.

---

## 1. Before You Start

Make sure the following are installed:

- [Git](https://git-scm.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- A GitHub account
- Access to this GitHub repository

Check that Git is installed:

```bash
git --version
```

Configure your Git name and email if this is your first time using Git:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the same email address connected to your GitHub account.

---

## 2. Clone the Repository

1. Open the repository on GitHub.

2. Click:

```text
Code → HTTPS → Copy URL
```

Example:

```text
https://github.com/USERNAME/REPOSITORY-NAME.git
```

3. Open **Visual Studio Code**.

4. Press:

```text
Ctrl + Shift + P
```

5. Type:

```text
Git: Clone
```

and press **Enter**.

6. Paste the repository URL that you copied from GitHub and press **Enter**.

7. Choose the folder where you want to save the project on your computer.

8. Wait for VS Code to finish cloning the repository.

9. When prompted with:

```text
Would you like to open the cloned repository?
```

Click **Open**.

10. The project is now cloned and ready to use.

---

## 3. Check the Current Branch

Check which branch you are currently using:

```bash
git branch
```

The branch with the `*` symbol is your current branch.

Example:

```text
* main
```

You can also check the current Git status:

```bash
git status
```

---

## 4. Update the Main Branch Before Starting Work

Before creating a new branch, always update your local `main` branch.

Switch to `main`:

```bash
git switch main
```

Download the latest changes:

```bash
git pull origin main
```

This ensures that your new branch starts from the latest version of the project.

---

## 5. Create Your Own Branch

Do not write code directly inside the `main` branch.

Create a separate branch for each feature, bug fix, or task.

Recommended branch naming format:

```text
feature/feature-name
fix/bug-name
docs/documentation-update
```

Examples:

```text
feature/login-page
feature/trip-planner
fix/navbar-error
docs/update-readme
```

Create and switch to a new branch:

```bash
git switch -c feature/your-feature-name
```

Example:

```bash
git switch -c feature/login-page
```

Check that you are on the correct branch:

```bash
git branch
```

Expected result:

```text
* feature/login-page
  main
```

---

## 6. Write and Test Your Code

Make the required changes using Visual Studio Code.

Before committing:

- Save all files.
- Test your code.
- Check that the project still runs.
- Remove unnecessary test files or debugging code.
- Make sure you did not include passwords, API keys, or private information.

Check which files were changed:

```bash
git status
```

---

## 7. Stage Your Changes

To stage one specific file:

```bash
git add filename
```

Example:

```bash
git add src/components/Login.jsx
```

To stage multiple specific files:

```bash
git add file1 file2
```

To stage all changed files:

```bash
git add .
```

Check the staged files:

```bash
git status
```

---

## 8. Commit Your Changes

Create a commit with a clear message:

```bash
git commit -m "Add login page validation"
```

Good commit message examples:

```text
Add user registration form
Fix navbar display on mobile
Update database setup instructions
Add validation for trip creation form
Remove unused CSS styles
```

Avoid unclear messages such as:

```text
update
changes
done
final
fix
```

A commit should normally contain one logical piece of work.

---

## 9. Push Your Branch to GitHub

The first time you push a new branch:

```bash
git push -u origin feature/your-feature-name
```

Example:

```bash
git push -u origin feature/login-page
```

After the first push, future updates can usually be pushed using:

```bash
git push
```

---

## 10. Open a Pull Request

After pushing your branch:

1. Open the repository on GitHub.
2. Click **Compare & pull request**.
3. Confirm that:
   - Base branch is `main`
   - Compare branch is your own branch
4. Enter a clear title.
5. Describe what you changed.
6. Mention any testing that was completed.
7. Click **Create pull request**.

Example pull request description:

```text
## Changes

- Added the login page
- Added email and password validation
- Added error messages for invalid input

## Testing

- Tested valid login
- Tested incorrect password
- Tested empty input fields
```

Your teammate should review the pull request before it is merged.

---

## 11. Update Your Branch Before Merging

The `main` branch may have changed while you were working.

Before merging, update your branch with the latest changes from `main`.

First, commit or save your current work.

Switch to `main`:

```bash
git switch main
```

Pull the latest changes:

```bash
git pull origin main
```

Switch back to your branch:

```bash
git switch feature/your-feature-name
```

Merge `main` into your branch:

```bash
git merge main
```

If there are no conflicts, push the updated branch:

```bash
git push
```

The pull request will update automatically.

---

## 12. Resolve Merge Conflicts

A merge conflict happens when two people change the same part of a file.

Git may show something similar to:

```text
<<<<<<< HEAD
Your branch code
=======
Code from main
>>>>>>> main
```

In Visual Studio Code, you may see options such as:

- Accept Current Change
- Accept Incoming Change
- Accept Both Changes
- Compare Changes

Review the code carefully and keep the correct version.

After resolving all conflicts:

```bash
git add .
```

Commit the conflict resolution:

```bash
git commit -m "Resolve merge conflicts with main"
```

Push the updated branch:

```bash
git push
```

Do not randomly accept changes without checking the code.

---

## 13. Merge the Pull Request into Main

After the pull request has been reviewed and approved:

1. Open the pull request on GitHub.
2. Click **Merge pull request**.
3. Click **Confirm merge**.

Recommended option:

```text
Squash and merge
```

This combines the branch commits into one clean commit before adding them to `main`.

Only merge when:

- The code has been reviewed.
- The code has been tested.
- Merge conflicts have been resolved.
- The project is still working.

---

## 15. Daily Recommended Workflow

At the beginning of your work:

```bash
git switch main
git pull origin main
git switch your branch name
git merge main
```

After writing and testing code:

```bash
git status
git add .
git commit -m "Describe the completed work"
git push
```

---


## 19. Important Team Rules

1. Do not code directly on `main`.
2. Create one branch for each task.
3. Pull the latest `main` branch before starting.
4. Use meaningful branch names.
5. Write clear commit messages.
6. Test your code before pushing.
7. Never upload passwords, API keys, `.env` files, or private credentials.
8. Use pull requests to merge code.
9. Review your teammate's code before merging.
10. Resolve conflicts carefully.
11. Keep commits focused and easy to understand.
12. Communicate before changing shared files or major project structures.

---