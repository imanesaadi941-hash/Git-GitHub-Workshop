# Git & GitHub Hands-On Workshop (02/12/2026) 
## My first GitHub workshop modification - Imane Saadi.

Welcome to the practical Git & GitHub workshop. By the end of this session, you will know how to configure Git, sync repositories between your machine and GitHub, manage branches, resolve merge conflicts, and open Pull Requests.

---

## Before You Start (How to Submit Your Work)

1. Click the **Issues** tab at the top of this repository.
2. Click **New issue** (the **Workshop Submission** form will open).
3. Replace `[Full Name]` in the title with your real name and fill in the **Full Name** field.
4. **Keep this tab open** while you work. Fill in each `[Ex X - QY]` box as you finish the matching step below, check off completed exercises at the top, and click **Submit new issue** at the end of class.

> **Terminal Tip:** Windows users should run all commands in **Git Bash** (installed automatically with Git) so every command works identically across Windows, macOS, and Linux.
> **Auth Tip:** On your first `git push`, Windows will open a GitHub sign-in window in your browser. If you are on Linux/macOS over HTTPS, use a GitHub Personal Access Token (PAT) instead of your account password.

---

## Exercise 0: One-Time Setup
*Goal: Verify Git is installed and configure your commit identity.*

1. Check that Git is installed and note the version number. **-> Answer `[Ex 0 - Q1]`**
2. Set your global Git username (`user.name`). **-> Answer `[Ex 0 - Q2]`**
3. Set your global Git email (`user.email`) using the same email as your GitHub account. **-> Answer `[Ex 0 - Q3]`**
4. Verify your settings with `git config --list`.

---

## Exercise 1: Clone a Repo (Remote to Local)
*Goal: Pull an existing GitHub repository to your machine, modify it, and push your changes back.*

1. On GitHub, click **`+` -> New repository**, name it `git-clone-practice`, keep it **Public**, check **Add a README file**, and click **Create repository**. **-> Paste the link in `[Ex 1 - Repo]`**
2. Click the green **`<> Code`** button and copy the **HTTPS** URL.
3. In your terminal, clone the repository to your computer and enter the folder (`cd git-clone-practice`). **-> Answer `[Ex 1 - Q1]`**
4. Open `README.md`, add a line with your full name, and save the file.
5. Check the repository status before staging. **-> Answer `[Ex 1 - Q2]`**
6. Stage `README.md`. **-> Answer `[Ex 1 - Q3]`**
7. Commit your change with a descriptive message (e.g., `"Add my name to README"`). **-> Answer `[Ex 1 - Q4]`**
8. Push your commit back to GitHub and refresh the browser to confirm your update is live. **-> Answer `[Ex 1 - Q5]`**

---

## Exercise 2: Push a Local Project (Local to Remote)
*Goal: Turn a brand-new local folder into a GitHub repository.*

1. Leave the previous folder, create a new folder named `git-local-project`, and enter it:
   ```bash
   cd ..
   mkdir git-local-project
   cd git-local-project
   ```
2. Initialize Git inside this folder. **-> Answer `[Ex 2 - Q1]`**
3. Create `index.txt` with one line of text, then stage and make your initial commit:
   ```bash
   echo "First line" > index.txt
   ```
4. Add a second line to `index.txt`:
   ```bash
   echo "Second line" >> index.txt
   ```
5. Inspect the exact line difference in `index.txt` before staging. **-> Answer `[Ex 2 - Q2]`**
6. Stage and commit the updated `index.txt`.
7. On GitHub, create a new **empty** public repository named `git-local-project` (**do not** check "Add a README file"). **-> Paste the link in `[Ex 2 - Repo]`**
8. Make sure your local branch is named `main` (`git branch -M main`), then link your local repository to GitHub as `origin`. **-> Answer `[Ex 2 - Q3]`**
9. Push your local `main` branch to GitHub for the first time (setting upstream tracking). **-> Answer `[Ex 2 - Q4]`**
10. Run `git log --oneline` and copy the output. **-> Answer `[Ex 2 - Q5]`**

---

## Exercise 3: Branching & Merging
*Goal: Build a new feature on an isolated branch and merge it back into `main`.*

1. Inside `git-local-project`, create and switch to a new branch named `feature-notes`. **-> Answer `[Ex 3 - Q1]`**
2. Create `notes.txt`, stage it, and commit it on `feature-notes`:
   ```bash
   echo "Feature branch notes" > notes.txt
   ```
3. Switch back to `main` and list the files in your folder (`ls`). **-> Answer `[Ex 3 - Q2]`**
4. Merge `feature-notes` into `main` and verify `notes.txt` is now present. **-> Answer `[Ex 3 - Q3]`**
5. Delete the merged `feature-notes` branch. **-> Answer `[Ex 3 - Q4]`**
6. Push your updated `main` branch to GitHub.

---

## Exercise 4: Pulling Remote Changes
*Goal: Sync your local repository when changes are made remotely.*

1. Open `git-clone-practice` on GitHub, click `README.md`, click the **pencil icon** (`Edit this file`), add a new line, and click **Commit changes**.
2. In your terminal, navigate back into your local `git-clone-practice` folder:
   ```bash
   cd ../git-clone-practice
   ```
3. Pull the remote commit down to your machine and open `README.md` to confirm the new line appeared. **-> Answer `[Ex 4 - Q1]`**

---

## Exercise 5: Resolving a Merge Conflict
*Goal: Trigger a real merge conflict in a safe repo and resolve it manually.*

1. On GitHub, edit **line 1** of `README.md` in `git-clone-practice` to say `Hello from GitHub` and click **Commit changes**.
2. **Without pulling**, edit **line 1** of your local `README.md` to say `Hello from Local`, then stage and commit it locally.
3. Try to sync with GitHub — Git will pause and report a **CONFLICT**. **-> Answer `[Ex 5 - Q1]`**
4. Open `README.md` in your text editor. Remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) and keep `Hello from GitHub and Local`.
5. Stage the resolved file, commit it (e.g., `"Resolve README merge conflict"`), and push to GitHub. **-> Answer `[Ex 5 - Q2]`**
6. On GitHub, open your repository -> click **Commits** -> click your conflict-resolution commit -> copy its URL. **-> Answer `[Ex 5 - Q3]`**

---

## Exercise 6: Pull Requests (Team Workflow)
*Goal: Propose and merge changes using the standard team Pull Request workflow.*

1. Inside `git-clone-practice`, create and switch to a new branch named `update-readme`.
2. Add a line to `README.md`, stage it, and commit it:
   ```bash
   echo "Updated via Pull Request" >> README.md
   ```
3. Push the `update-readme` branch itself to GitHub. **-> Answer `[Ex 6 - Q1]`**
4. Open your repository on GitHub, click **Compare & pull request**, click **Create pull request**, inspect the **Files changed** tab, and click **Merge pull request -> Confirm merge**. **-> Paste the PR link in `[Ex 6 - Q2]`**
5. Back in your terminal, switch to `main` and pull the merged changes from GitHub. **-> Answer `[Ex 6 - Q3]`**

---

## Final Step: Submit Your Work

1. Export your Git command history and paste the output into **`[Final]`**:
   * **Git Bash (Windows) / macOS / Linux:**
     ```bash
     history | grep git
     ```
   * **Windows PowerShell:**
     ```powershell
     (Get-History).CommandLine | Select-String "git"
     ```
2. Scroll to the top of your **Workshop Submission** tab, check off every exercise you completed, and click **Submit new issue**.
