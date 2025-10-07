# 🧠 Git & GitHub — Complete Notes 

## 🔹 What is Git & GitHub?

| Concept    | Description                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Git**    | A distributed **version control system** that tracks changes in your source code locally (on your system).                        |
| **GitHub** | A **cloud-based platform** where your Git repositories are stored and shared with others. It’s used for collaboration and backup. |

---

### 🧩 Real-Time Analogy

* Think of **Git** like your **local diary** — you write everything in it, but no one else sees it.
* **GitHub** is like **publishing your diary online** — everyone (your team) can see, download, or contribute.

---

## 🔸 GitHub Alternatives

* **GitLab**
* **Bitbucket**
* **Tortoise SVN**

---

## 🔹 Git Components Overview

| Term                  | Meaning                                                                     |
| --------------------- | --------------------------------------------------------------------------- |
| **Git Bash**          | Command-line tool (terminal) to run Git commands locally.                   |
| **GitHub Account**    | Needed to host repositories in the cloud.                                   |
| **Repository (Repo)** | A project folder tracked by Git.                                            |
| **README.md**         | A text file that explains your project (what it does, how to run it, etc.). |

---

## 🔹 Git File Lifecycle / Stages

| Stage         | Description                                                            |
| ------------- | ---------------------------------------------------------------------- |
| **Untracked** | File exists in your system but Git doesn’t know about it yet.          |
| **Staged**    | File is added to Git’s “to be committed” list (via `git add`).         |
| **Committed** | Git has saved a snapshot (version) of the staged files.                |
| **Unstaged**  | Tracked file has been modified after commit (needs to be added again). |
| **Pushed**    | Committed changes have been uploaded to GitHub.                        |

🧩 **Example:**

```bash
# new file created
echo "Hello" > hello.java
git status          # → shows untracked
git add hello.java  # → now staged
git commit -m "Initial commit"  # → now committed
git push            # → uploaded to GitHub
```

---

## 🔹 Upstream & Downstream

| Term           | Description                      |
| -------------- | -------------------------------- |
| **Upstream**   | Remote (GitHub/Cloud) repository |
| **Downstream** | Local (your system) repository   |

---

## 🔹 Setting Up Git for First Time

```bash
git config --global user.name "SURESH-FLM"
git config --global user.email "suresh@email.com"
```

🔍 **To verify setup:**

```bash
git config --list
```

💡 *Tip:* This setup is one-time per system. First-time push will open browser authentication; then Git stores credentials.

---

## 🔹 Git Workflow Steps

---

### 1️⃣ **Initialize Git Repository**

🎯 Start Git tracking in a folder

```bash
git init
```

🧩 *Example:*
You created a folder `EmployeeApp`. Run `git init` inside it → Git starts tracking changes in that folder.

---

### 2️⃣ **Check Status**

```bash
git status
```

📘 Shows which files are:

* Untracked
* Modified
* Staged

---

### 3️⃣ **Add Files**

```bash
git add <filename>        # add single file
git add .                 # add all files
git add *.java            # add only Java files
```

💡 *Example:*
If you modified `EmployeeService.java`, use `git add EmployeeService.java`.

---

### 4️⃣ **Commit Changes**

```bash
git commit -m "Added service class"
```

💡 *Commit messages* are **mandatory**.
They help you or others understand what changed.

---

### 5️⃣ **Connect to Remote Repo**

```bash
git remote add origin <repo_url>
```

📘 Example:

```bash
git remote add origin https://github.com/SURESH-FLM/EmployeeApp.git
```

✅ To verify:

```bash
git remote -v
```

---

### 6️⃣ **Push Code to GitHub**

```bash
git push -u origin main   # (first push)
git push                  # (next times)
```

💡 The `-u` links your local branch to remote, so future pushes don’t need full command.

---

## 🔹 Working With Existing Projects

### **Clone Repository**

```bash
git clone <repo_url>
```

🧩 Example:

```bash
git clone https://github.com/flm-training/EmployeePortal.git
```

📘 It downloads full repo with commit history.

---

### **Pull Latest Changes**

```bash
git pull
```

💡 Always run this **before starting new work** to avoid conflicts.

---

## 🔹 Branching & Checkout

### **Create a New Branch**

```bash
git checkout -b feature/login
```

📘 This creates a new branch and switches to it.

### **Switch to Existing Branch**

```bash
git checkout main
```

### **Merge a Branch**

```bash
git merge feature/login
```

💡 Always merge after pulling the latest main branch.

---

## 🔹 Git Stash

🧩 *Use case:* You are working on something but need to switch branches temporarily.

```bash
git stash          # saves your uncommitted changes
git stash list     # shows all stashes
git stash pop      # reapplies last stashed changes
```

💡 Helps when you need to “pause” your changes.

---

## 🔹 Git Fetch

```bash
git fetch
```

🎯 Brings latest data (branches, tags) from remote **without merging**.
Then you can checkout new branches or inspect changes.

---

## 🔹 Git Log

```bash
git log
```

📘 Shows all commits, author, and timestamp.

💡 Use `git log --oneline` for compact view.

---

## 🔹 Merge Conflicts

💥 Occur when two people change the same file differently.

🧩 Example:

* You change line 10 in `Employee.java`.
* Teammate also changes line 10.
* When you pull → conflict markers appear.

```text
<<<<<<< HEAD
Your version
=======
Teammate version
>>>>>>> main
```

✅ Fix manually, then:

```bash
git add .
git commit -m "Resolved merge conflict"
```

💡 Always **pull before push** to minimize conflicts.

---

## 🔹 Fork (Real-Time Example)

🎯 **Goal:** Work on another person’s GitHub project without changing their main repo.

🧩 Example:

* You like a project `flm/StudentApp`.
* You click **Fork** on GitHub.
* Now you have `SURESH-FLM/StudentApp` in your account.

🧱 Steps:

1. Fork project from GitHub UI.
2. Clone it to local:

   ```bash
   git clone https://github.com/SURESH-FLM/StudentApp.git
   ```
3. Make changes locally, commit, push to *your* fork.
4. Create a **Pull Request (PR)** to original repo.

💡 Used heavily in **open-source** contributions.

---

## 🔹 Merge vs Rebase

| Concept     | Merge                                | Rebase                                      |
| ----------- | ------------------------------------ | ------------------------------------------- |
| **Purpose** | Combines changes from two branches   | Moves your commits on top of another branch |
| **History** | Keeps all merge commits (non-linear) | Creates clean, linear history               |
| **Safety**  | Safer for collaboration              | Risky if used on shared branches            |

🧩 Example:

```bash
git checkout feature/login
git rebase main
```

💡 *Rebase* is preferred for clean personal history, *Merge* for team-safe merges.

---

## 🔹 Rebase (Deep Example)

🎯 You’re behind main branch and want to replay your changes.

🧱 Steps:

```bash
git checkout feature/profile
git fetch origin
git rebase origin/main
```

If conflicts occur → fix → `git rebase --continue`.

💡 Use **rebase** before pushing your feature branch.

---

## 🔹 Patch Files

🎯 Create a patch file (used for code reviews or applying changes manually).

```bash
git diff --staged > changes.patch
```

💡 To apply patch:

```bash
git apply changes.patch
```

🧩 Example:
You fixed a bug in one repo and want to apply the same fix in another — patch is used.

---

## 🔹 Real-Time Team Workflow (Best Practice)

| Step | Developer Task                                      |
| ---- | --------------------------------------------------- |
| 1    | Clone the repo (`git clone`)                        |
| 2    | Create a new branch (`git checkout -b feature/...`) |
| 3    | Make code changes                                   |
| 4    | Add & commit changes                                |
| 5    | Pull latest from main (`git pull origin main`)      |
| 6    | Fix any conflicts                                   |
| 7    | Push your branch                                    |
| 8    | Create a Pull Request                               |
| 9    | Reviewer merges PR to main                          |
| 10   | Delete feature branch                               |

💡 Always pull before starting new work to avoid conflicts.

---

## ✅ Summary Mind Map

```
Local System → (git init → add → commit)
↓
Connect Remote (git remote add origin)
↓
Push (git push)
↓
Team Collaboration (branch → merge/rebase → pull request)
↓
Maintenance (stash, fetch, log, patch)
```
