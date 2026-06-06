# Day 1: Git & GitHub — Complete Setup to First Push

> **Duration:** 2 Hours
> **Audience:** Complete beginners — no prior Git/GitHub knowledge
> **Goal:** Students install Git, create GitHub account, connect terminal to GitHub, and push their first project
> **Date:** 5th June 2026

---

## Lesson Plan (Time Breakdown)

| Time | Duration | Topic |
|------|----------|-------|
| 0:00 | 10 min | What is Git & GitHub? Why do we need it? |
| 0:10 | 15 min | Git Installation (Mac, Windows, Linux) |
| 0:25 | 15 min | GitHub Account Creation & Setup |
| 0:40 | 10 min | Connect Terminal to GitHub (Authentication) |
| 0:50 | 10 min | Git Configuration (username, email, defaults) |
| 1:00 | 10 min | **BREAK** |
| 1:10 | 15 min | First Repository — git init, add, commit |
| 1:25 | 15 min | Push to GitHub — remote, push, clone |
| 1:40 | 10 min | Branching & Merging |
| 1:50 | 10 min | Recap, Cheat Sheet & Homework |

---

## Part 1: What is Git & GitHub? (10 min)

### The Problem (3 min)

> *"Has anyone done this before?"*

**Show on screen:**

```
project/
├── app.py
├── app_v2.py
├── app_v2_final.py
├── app_v2_final_REAL.py
├── app_v2_final_REAL_FIXED.py
└── app_backup_jan15_do_not_delete.py
```

> *"This is chaos. No one knows which version works.
> If you break something, you can't go back.
> If two people edit the same file — someone's work is lost."*

### What is Git? (3 min)

**Write on board:**

```
Git = Time Machine for your code

✓ Save snapshots of your code (called "commits")
✓ Go back to any previous version — anytime
✓ Work on new features without breaking main code
✓ Multiple people work on the same project safely
✓ See WHO changed WHAT and WHEN
```

### Git vs GitHub (4 min)

**Draw on board:**

```
┌──────────────────────────┐          ┌──────────────────────────┐
│         GIT               │          │       GITHUB              │
│                           │          │                           │
│  - Tool on your computer  │  push ──►│  - Website (github.com)   │
│  - Tracks code changes    │          │  - Stores code online     │
│  - Works offline          │◄── pull  │  - Collaboration (teams)  │
│  - Command line tool      │          │  - Pull Requests, Issues  │
│  - Free & open source     │          │  - Free for public repos  │
│                           │          │                           │
│  Installed on YOUR laptop │          │  Lives on the INTERNET    │
└──────────────────────────┘          └──────────────────────────┘

Think of it like:
  Git    = Microsoft Word's "Track Changes" — but for code
  GitHub = Google Drive — stores your files online so others can access
```

> *"Git is used by EVERY software company in the world.
> GitHub is where 100+ million developers store their code.
> If you learn only ONE tool from this course — make it Git."*

---

## Part 2: Git Installation (15 min)

### For Windows Students

**Step-by-step (show on screen):**

```
1. Open browser → go to: https://git-scm.com/downloads/win
2. Click "Click here to download" (64-bit installer)
3. Run the installer:
   - Click Next on all screens (keep defaults)
   - IMPORTANT: On "Choosing the default editor" → select "Use Nano" or "Use VS Code"
   - IMPORTANT: On "Adjusting PATH" → select "Git from the command line and also from 3rd-party software"
   - Click Install → Finish
4. Open "Git Bash" from Start Menu (NOT cmd, NOT PowerShell)
```

**Verify in Git Bash:**

```bash
git --version
# Expected output: git version 2.45.2.windows.1 (or similar)
```

> *"Windows students: ALWAYS use Git Bash for this course, not CMD or PowerShell.
> Git Bash gives you a Linux-like terminal."*

### For Mac Students

**Option A: Using Homebrew (Recommended)**

```bash
# Step 1: Install Homebrew (if not installed)
# Open Terminal (Cmd + Space → type "Terminal")
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Step 2: Install Git
brew install git

# Step 3: Verify
git --version
# Expected output: git version 2.45.0
```

**Option B: Using Xcode Command Line Tools**

```bash
# Just run this — macOS will prompt to install
git --version
# If not installed, a popup appears → Click "Install"
# Wait for installation to complete

# Verify
git --version
```

### For Linux (Ubuntu/Debian) Students

```bash
# Step 1: Update package list
sudo apt update

# Step 2: Install Git
sudo apt install -y git

# Step 3: Verify
git --version
# Expected output: git version 2.43.0
```

### For Linux (CentOS/RHEL) Students

```bash
sudo yum install -y git
# or
sudo dnf install -y git

git --version
```

### Verify Everyone is Ready

> *"Everyone run this command now. Raise your hand if you see a version number:"*

```bash
git --version
```

> *"If you see `git version 2.x.x` — you're good!
> If you see `command not found` — raise your hand, I'll help."*

---

## Part 3: GitHub Account Creation & Setup (15 min)

### Step 1: Create a GitHub Account (5 min)

> *"Open your browser and follow along:"*

```
1. Go to: https://github.com
2. Click "Sign up"
3. Enter:
   - Email: your personal email (or college email)
   - Password: something strong (min 8 characters, mix of letters + numbers)
   - Username: choose carefully — this is your DEVELOPER IDENTITY
     Good: deepak-patil, john-doe-dev, priya2026
     Bad:  xXx_gamer_xXx, ilovepizza123
4. Verify email (check inbox for verification code)
5. Choose "Free" plan
6. Skip personalization (or fill if you want)
```

> *"Your GitHub username is like your resume for tech jobs.
> Recruiters WILL check your GitHub. Keep it professional."*

### Step 2: Set Up Profile (3 min)

```
1. Click your avatar (top right) → Settings
2. Add:
   - Name: Your full name
   - Bio: "DevOps Student at Techonsy" (or your own)
   - Location: Your city
3. Upload a profile photo (optional but recommended)
4. Click "Update profile"
```

### Step 3: Create a Personal Access Token (7 min)

> *"GitHub no longer allows password login from terminal.
> You need a Personal Access Token (PAT) — think of it as a special password for your terminal."*

**Show on screen step-by-step:**

```
1. Go to: https://github.com/settings/tokens
   (or: GitHub → Avatar → Settings → Developer settings → Personal access tokens → Tokens (classic))
2. Click "Generate new token" → "Generate new token (classic)"
3. Fill in:
   - Note: "my-laptop-token" (or "devops-class")
   - Expiration: 90 days (or "No expiration" for learning)
   - Scopes: CHECK these boxes:
     ☑ repo          (full access to repositories)
     ☑ workflow       (GitHub Actions)
4. Click "Generate token"
5. COPY THE TOKEN NOW — you will NEVER see it again!
6. Save it somewhere safe:
   - Paste in a text file on your desktop (temporary)
   - Or save in a password manager
```

**IMPORTANT — Tell students:**

```
┌──────────────────────────────────────────────────────────────┐
│  YOUR TOKEN LOOKS LIKE: ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxx      │
│                                                               │
│  - COPY IT NOW — GitHub shows it only ONCE                   │
│  - SAVE IT in a safe place (Notes app, password manager)     │
│  - NEVER share it with anyone                                │
│  - NEVER put it in your code                                 │
│  - This token = your password for terminal                   │
└──────────────────────────────────────────────────────────────┘
```

---

## Part 4: Connect Terminal to GitHub (10 min)

### Method 1: HTTPS with Token (Easiest — use this for class)

```bash
# Step 1: Tell Git to store your credentials (so you don't type token every time)

# Mac
git config --global credential.helper osxkeychain

# Windows (Git Bash)
git config --global credential.helper wincred

# Linux
git config --global credential.helper store
# (Warning: stores token in plain text file — fine for learning)
```

> *"Now the first time you push, Git will ask for your username and token.
> After that, it remembers."*

**Test it (we'll do this in Part 6 when we push):**

```
When prompted:
  Username: your-github-username
  Password: paste your token (ghp_xxxxxxxx) — NOT your GitHub password
```

### Method 2: GitHub CLI (Alternative — cleaner)

```bash
# Install GitHub CLI
# Mac
brew install gh

# Windows (in Git Bash or PowerShell)
winget install --id GitHub.cli

# Linux
sudo apt install gh       # Ubuntu (if available)
# or
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update && sudo apt install gh

# Login
gh auth login
# Choose:
#   ? What account do you want to log into? → GitHub.com
#   ? What is your preferred protocol? → HTTPS
#   ? Authenticate Git with your GitHub credentials? → Yes
#   ? How would you like to authenticate? → Login with a web browser
# Copy the one-time code, press Enter
# Browser opens → paste code → Authorize

# Verify
gh auth status
# Output: ✓ Logged in to github.com account YourUsername
```

### Method 3: SSH Key (Professional — show briefly, optional for students)

```bash
# Generate SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"
# Press Enter 3 times (default location, no passphrase for now)

# Copy the public key
# Mac
cat ~/.ssh/id_ed25519.pub | pbcopy

# Linux
cat ~/.ssh/id_ed25519.pub
# Copy the output manually

# Windows (Git Bash)
cat ~/.ssh/id_ed25519.pub | clip

# Add to GitHub:
# Go to: github.com → Settings → SSH and GPG keys → New SSH key
# Title: "My Laptop"
# Paste the key → Add SSH key

# Test connection
ssh -T git@github.com
# Output: Hi YourUsername! You've successfully authenticated
```

> *"For this class, use Method 1 (HTTPS + Token) or Method 2 (gh CLI).
> SSH is for later when you're comfortable."*

---

## Part 5: Git Configuration (10 min)

### Set Your Identity

> *"Everyone type these commands. Replace with YOUR name and email:"*

```bash
# Set your name (same as GitHub)
git config --global user.name "Your Full Name"

# Set your email (MUST match your GitHub email)
git config --global user.email "your.email@example.com"

# Set default branch name to "main" (modern standard)
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "nano"
# (or "code --wait" if using VS Code)
```

### Verify Configuration

```bash
git config --list
# Output:
# user.name=Your Full Name
# user.email=your.email@example.com
# init.defaultbranch=main
# core.editor=nano
```

> *"This is a ONE-TIME setup. Git now attaches your name and email to every commit."*

### Where is this stored?

```bash
# View the global config file
cat ~/.gitconfig
```

```
# Output:
[user]
    name = Your Full Name
    email = your.email@example.com
[init]
    defaultBranch = main
[core]
    editor = nano
```

---

## BREAK (10 min)

> *"Take 10 minutes. Make sure Git is installed, GitHub account is created,
> and you have your token saved. After break we start coding!"*

---

## Part 6: First Repository — Local (15 min)

### Create a Project (5 min)

> *"Follow along. Type exactly what I type:"*

```bash
# Create project folder
mkdir my-first-project
cd my-first-project

# Initialize Git
git init
# Output: Initialized empty Git repository in .../my-first-project/.git/
```

> *"Git created a hidden `.git` folder. This stores ALL your history. NEVER delete it."*

```bash
# Create your first file
echo "# My First Project" > README.md
echo "Learning Git and GitHub at Techonsy" >> README.md

# Check status
git status
```

**Explain output to students:**

```
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md          ← Git SEES the file but is NOT tracking it

nothing added to commit but untracked files present
```

### The Three-Step Workflow (10 min)

**Draw on board:**

```
┌──────────────┐   git add    ┌──────────────┐  git commit  ┌──────────────┐
│   WORKING     │ ───────────►│   STAGING     │ ───────────►│  REPOSITORY  │
│   DIRECTORY   │             │   AREA        │             │  (History)   │
│               │             │               │             │              │
│  You edit     │             │  "Ready to    │             │  Saved       │
│  files here   │             │   save" list  │             │  forever     │
└──────────────┘             └──────────────┘             └──────────────┘

Analogy:
  Working Directory = Your desk (messy, work in progress)
  Staging Area      = Packing box (selected items ready to ship)
  Repository        = Warehouse (permanent storage with labels)
```

```bash
# STEP 1: Stage (add to staging area)
git add README.md

# Check status — see the difference
git status
# Output: Changes to be committed:
#           new file:   README.md      ← Moved to staging!
```

```bash
# STEP 2: Commit (save the snapshot)
git commit -m "Initial commit: add README"
# Output: [main (root-commit) abc1234] Initial commit: add README
#  1 file changed, 2 insertions(+)
```

> *"You just saved your first snapshot! Let's make more changes:"*

```bash
# Create more files
echo "print('Hello DevOps!')" > app.py
echo "node_modules/" > .gitignore

# Stage ALL files at once
git add .

# Commit
git commit -m "Add Python app and gitignore"
```

```bash
# One more change
echo "print('Version 2')" >> app.py
git add app.py
git commit -m "Update app to version 2"

# View your commit history
git log --oneline
# Output:
# ghi789 Update app to version 2
# def456 Add Python app and gitignore
# abc123 Initial commit: add README
```

> *"3 commits = 3 snapshots. You can go back to any of them."*

### Quick Exercise: Undo a Mistake (2 min)

```bash
# Accidentally overwrite your file
echo "OOPS WRONG CONTENT" > app.py
cat app.py
# Output: OOPS WRONG CONTENT

# UNDO — restore to last committed version
git restore app.py
cat app.py
# Output: print('Hello DevOps!')
#         print('Version 2')

# Saved! Git brought back the correct version.
```

---

## Part 7: Push to GitHub (15 min)

### Step 1: Create a Repository on GitHub (5 min)

> *"Go to GitHub in your browser:"*

```
1. Go to: https://github.com/new
   (or click "+" icon → "New repository" on GitHub)
2. Fill in:
   - Repository name: my-first-project
   - Description: "My first Git and GitHub project"
   - Visibility: Public
   - DO NOT check "Add a README file" (we already have one)
   - DO NOT add .gitignore (we already have one)
3. Click "Create repository"
4. You'll see setup instructions — we'll use "push an existing repository"
```

### Step 2: Connect and Push (5 min)

```bash
# Add GitHub as the remote (copy YOUR URL from GitHub)
git remote add origin https://github.com/YOUR-USERNAME/my-first-project.git

# Verify remote was added
git remote -v
# Output:
# origin  https://github.com/YOUR-USERNAME/my-first-project.git (fetch)
# origin  https://github.com/YOUR-USERNAME/my-first-project.git (push)

# Push your code to GitHub!
git push -u origin main
```

**First time push — students will see a login prompt:**

```
If using HTTPS Token:
  Username: your-github-username
  Password: ghp_xxxxxxxxxxxx  (paste your token, NOT your GitHub password)
                               (you won't see characters while pasting — that's normal)

If using gh CLI:
  Already authenticated — no prompt needed!
```

```
# Expected output:
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Writing objects: 100% (9/9), 789 bytes | 789.00 KiB/s, done.
Total 9 (delta 1), reused 0 (delta 0)
To https://github.com/YOUR-USERNAME/my-first-project.git
 * [new branch]      main -> main
Branch 'main' set up to track remote branch 'main' from 'origin'.
```

> *"NOW GO TO YOUR GITHUB — refresh the page — you'll see your code!"*

### Step 3: Verify on GitHub (2 min)

```
Open: https://github.com/YOUR-USERNAME/my-first-project

You should see:
  - README.md displayed on the page
  - app.py file
  - .gitignore file
  - 3 commits in the history
```

> *"Congratulations! Your code is now on the internet.
> Anyone with the link can see it. This is how developers share code."*

### The Full Picture

**Draw on board:**

```
YOUR LAPTOP                              GITHUB (Internet)
┌─────────────────┐                     ┌─────────────────┐
│ Working Directory│                     │  Remote Repo    │
│       ↓ git add  │                     │  (origin)       │
│ Staging Area     │                     │                 │
│       ↓ git commit│    git push ──────►│  Your code      │
│ Local Repository │                     │  stored online  │
│                  │◄────── git pull ────│                 │
└─────────────────┘                     └─────────────────┘

  git push  = Upload your commits to GitHub
  git pull  = Download others' commits from GitHub
  git clone = Download entire repository for the first time
```

### Bonus: Clone a Repository (3 min)

```bash
# Go to home directory
cd ~

# Clone someone's repo (example: your own repo from another location)
git clone https://github.com/YOUR-USERNAME/my-first-project.git my-project-copy

# Enter the cloned folder
cd my-project-copy

# See the files — everything is here!
ls
# Output: README.md  app.py  .gitignore

# See the history — all commits are here!
git log --oneline
```

> *"git clone = download a complete copy of any public repository.
> This is how you get other people's code."*

---

## Part 8: Branching & Merging (10 min)

### What are Branches? (3 min)

**Draw on board:**

```
main:     ──A──B──C──────────M──
                │            ↑
feature:        └──D──E──F───┘ (merge)

  main    = production code (always working)
  feature = your work area (experiment safely)
  M       = merge commit (combines both)
```

> *"A branch is a parallel universe for your code.
> You work on your feature without touching the main code.
> When done — merge it back."*

### Live Demo (7 min)

```bash
# Go back to our project
cd ~/my-first-project

# See current branch
git branch
# Output: * main

# Create a new branch and switch to it
git checkout -b feature-greeting
# Output: Switched to a new branch 'feature-greeting'

# Verify
git branch
# Output:   main
#         * feature-greeting    ← you are here now
```

```bash
# Make a change on the feature branch
echo "" >> app.py
echo "print('Welcome to Techonsy DevOps Course!')" >> app.py

# Commit the change
git add app.py
git commit -m "Add welcome message"
```

```bash
# Switch back to main
git checkout main

# Check app.py — welcome message is NOT here!
cat app.py
# Output: print('Hello DevOps!')
#         print('Version 2')
# (No welcome message — it's only on the feature branch)
```

> *"See? Main is untouched. Your new code is safely on the feature branch."*

```bash
# Merge the feature into main
git merge feature-greeting
# Output: Updating abc123..def456
#         Fast-forward
#          app.py | 2 ++

# Check app.py — now it has the welcome message!
cat app.py
# Output: print('Hello DevOps!')
#         print('Version 2')
#
#         print('Welcome to Techonsy DevOps Course!')
```

```bash
# Push the updated main to GitHub
git push

# Delete the feature branch (it's been merged)
git branch -d feature-greeting

# See the history
git log --oneline
```

> *"This is how EVERY company works:*
> 1. *Create a branch for your task*
> 2. *Make your changes*
> 3. *Merge back to main when done*
> 4. *Push to GitHub*
> 5. *Delete the branch"*

---

## Part 9: Recap & Homework (10 min)

### Quick Quiz — Ask Students (3 min)

| Question | Expected Answer |
|----------|----------------|
| What is Git? | Version control tool — tracks code changes |
| What is GitHub? | Website that hosts Git repos online |
| What does `git init` do? | Creates a new Git repository |
| What does `git add .` do? | Stages all changed files |
| What does `git commit -m "msg"` do? | Saves a snapshot with a message |
| What does `git push` do? | Uploads commits to GitHub |
| What does `git clone` do? | Downloads a repo from GitHub |
| What does `git checkout -b name` do? | Creates and switches to a new branch |
| What is a Personal Access Token? | Special password for terminal GitHub access |
| What are the 3 areas of Git? | Working Directory → Staging → Repository |

### Cheat Sheet (Give to Students — print or share)

```
┌──────────────────────────────────────────────────────────────┐
│             GIT & GITHUB CHEAT SHEET — Day 1                  │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  ONE-TIME SETUP:                                              │
│    git config --global user.name "Your Name"                 │
│    git config --global user.email "your@email.com"           │
│    git config --global init.defaultBranch main               │
│                                                               │
│  CREATE & CLONE:                                              │
│    git init                   → New local repository          │
│    git clone <url>            → Download repo from GitHub     │
│                                                               │
│  DAILY WORKFLOW (do this 100 times a day):                    │
│    git status                 → See what changed              │
│    git add <file>             → Stage a file                  │
│    git add .                  → Stage ALL files               │
│    git diff                   → See what changed (details)    │
│    git commit -m "message"    → Save a snapshot               │
│    git log --oneline          → View commit history           │
│                                                               │
│  GITHUB (remote):                                             │
│    git remote add origin <url> → Connect to GitHub            │
│    git push -u origin main     → First push                   │
│    git push                    → Push after first time        │
│    git pull                    → Download latest from GitHub  │
│                                                               │
│  BRANCHES:                                                    │
│    git branch                 → List branches                 │
│    git checkout -b <name>     → Create & switch to branch     │
│    git checkout main          → Switch back to main           │
│    git merge <branch>         → Merge branch into current     │
│    git branch -d <name>       → Delete branch                 │
│                                                               │
│  UNDO:                                                        │
│    git restore <file>         → Undo uncommitted changes      │
│                                                               │
│  THE GOLDEN RULE:                                             │
│    edit → git add → git commit → git push                     │
│    (change) → (stage) → (save) → (upload)                     │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### Homework Assignment

```
┌──────────────────────────────────────────────────────────────┐
│                HOMEWORK — Due Next Class                      │
│                                                               │
│  1. Create a new folder: "devops-homework-01"                │
│  2. git init                                                  │
│  3. Create these files and commit EACH separately:           │
│     - about.txt  → Your name, city, why you joined DevOps   │
│     - skills.txt → List 3 skills you already have            │
│     - goals.txt  → List 3 goals for this course             │
│  4. Create a GitHub repo named "devops-homework-01"          │
│  5. Push your code to GitHub                                  │
│  6. Create a branch "add-hobbies"                            │
│  7. Add hobbies.txt on that branch                           │
│  8. Merge it back to main and push                           │
│  9. Share your GitHub repo link with me                      │
│                                                               │
│  Your git log --oneline should look like:                    │
│                                                               │
│    abc1234 Merge branch 'add-hobbies'                        │
│    def5678 Add hobbies                                        │
│    ghi9012 Add goals for DevOps course                       │
│    jkl3456 Add current skills                                │
│    mno7890 Add about me information                          │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting Guide (Common Student Issues)

### "git push asks for password and it fails"

```
Problem: Using GitHub password instead of token
Fix: Use your Personal Access Token (ghp_xxxx) as the password

If wrong password was cached:
  Mac:    git credential-osxkeychain erase (then try push again)
  Windows: Control Panel → Credential Manager → Windows Credentials
           → find github.com → Remove → try push again
  Linux:  rm ~/.git-credentials (then try push again)
```

### "error: remote origin already exists"

```bash
# Remove old remote and add again
git remote remove origin
git remote add origin https://github.com/YOUR-USERNAME/repo-name.git
```

### "Updates were rejected because the remote contains work"

```bash
# Pull first, then push
git pull origin main --rebase
git push
```

### "fatal: not a git repository"

```bash
# You're not inside a git folder. Either:
cd my-first-project     # Navigate to your project
# or
git init                # Initialize git in current folder
```

### "nothing to commit, working tree clean"

```
This is NOT an error! It means all your changes are already committed.
Make some changes first, then add and commit.
```

### Password characters don't show while typing

```
This is NORMAL on terminal. When you paste your token, you won't see
any characters (no dots, no stars, nothing). Just paste and press Enter.
```

---

## Teaching Tips

- **Go SLOW** — students are using terminal for the first time
- **Show `git status` after EVERY command** — students need to see what changed
- **Repeat "edit → add → commit → push"** at least 10 times during class
- Walk around and **check student screens** during exercises
- **Make a mistake on purpose** — show `git restore` and `git status`
- After each section: *"Everyone show me your terminal. Raise hand if stuck."*
- **Common blocker:** GitHub authentication — spend extra time here if needed
- Keep Git Bash / Terminal visible on projector the entire time
