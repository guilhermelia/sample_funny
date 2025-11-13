# 🚀 Git Commands for the Chaos Guide

## 📝 Quick Setup (Copy-Paste These Commands)

### 1️⃣ Initialize Git

```bash
# Navigate to your guide directory
cd path/to/fastapi-chaos-guide

# Initialize Git repository
git init

# Check status
git status
```

### 2️⃣ Add All Files

```bash
# Add all files to staging
git add .

# Verify what's staged
git status
```

### 3️⃣ Create Initial Commit

```bash
# Create your first commit with a descriptive message
git commit -m "feat: add Ultimate FastAPI Chaos Guide for MCP server testing"

# Verify commit
git log --oneline
```

### 4️⃣ Create GitHub Repository

**Option A: Using GitHub CLI (Easiest!)**

```bash
# If you don't have GitHub CLI, install it first:
# macOS: brew install gh
# Windows: winget install GitHub.cli
# Linux: See https://github.com/cli/cli#installation

# Login to GitHub (only needed once)
gh auth login

# Create PUBLIC repository and push
gh repo create fastapi-chaos-guide --public --source=. --remote=origin --push

# OR create PRIVATE repository
gh repo create fastapi-chaos-guide --private --source=. --remote=origin --push
```

**Option B: Manual Setup (Traditional Way)**

```bash
# 1. Go to https://github.com/new
# 2. Repository name: fastapi-chaos-guide
# 3. Choose Public or Private
# 4. DON'T check "Initialize with README" (we already have files!)
# 5. Click "Create repository"

# 6. Back in your terminal, add the remote:
git remote add origin https://github.com/YOUR_USERNAME/fastapi-chaos-guide.git

# 7. Rename branch to main (if needed)
git branch -M main

# 8. Push to GitHub
git push -u origin main
```

### 5️⃣ Verify Upload

```bash
# Check remote is set correctly
git remote -v

# Should show:
# origin  https://github.com/YOUR_USERNAME/fastapi-chaos-guide.git (fetch)
# origin  https://github.com/YOUR_USERNAME/fastapi-chaos-guide.git (push)
```

---

## 🔄 Making Updates

### Update Files and Push

```bash
# 1. Make your changes to files

# 2. Check what changed
git status
git diff

# 3. Add changes
git add .
# Or add specific files:
git add ULTIMATE_FASTAPI_CHAOS_GUIDE.md
git add README.md

# 4. Commit with message
git commit -m "docs: update chaos guide with more examples"

# 5. Push to GitHub
git push
```

### Good Commit Messages

```bash
# Use conventional commits format: <type>: <description>

feat:     New features or additions
git commit -m "feat: add Docker deployment section"

docs:     Documentation changes
git commit -m "docs: improve folder structure explanation"

fix:      Bug fixes or corrections
git commit -m "fix: correct typo in example code"

style:    Formatting, no code change
git commit -m "style: format code blocks consistently"

refactor: Code restructuring
git commit -m "refactor: reorganize verification checklist"

test:     Adding or updating tests
git commit -m "test: add verification examples"

chore:    Maintenance tasks
git commit -m "chore: update framework config"
```

---

## 🌿 Working with Branches (Optional)

```bash
# Create a new branch for features
git checkout -b feature/add-docker-guide

# Make changes, then commit
git add .
git commit -m "feat: add Docker deployment instructions"

# Push branch to GitHub
git push -u origin feature/add-docker-guide

# Switch back to main
git checkout main

# Merge the feature branch
git merge feature/add-docker-guide

# Push merged changes
git push

# Delete local branch (optional)
git branch -d feature/add-docker-guide

# Delete remote branch (optional)
git push origin --delete feature/add-docker-guide
```

---

## 🏷️ Creating Releases

```bash
# Create a version tag
git tag -a v1.0.0 -m "Release v1.0.0: Complete Chaos Guide"

# Push tag to GitHub
git push origin v1.0.0

# Or push all tags
git push --tags

# View all tags
git tag -l

# Delete a tag (if needed)
git tag -d v1.0.0
git push origin --delete v1.0.0
```

---

## 🔧 Useful Git Commands

### View History

```bash
# Full log
git log

# Compact view
git log --oneline

# With graph
git log --oneline --graph --all

# Last 5 commits
git log -5

# Show changes in each commit
git log -p

# Show specific file history
git log -- ULTIMATE_FASTAPI_CHAOS_GUIDE.md
```

### Undo Changes

```bash
# Discard local changes (before staging)
git checkout -- filename.md

# Unstage file (keep changes)
git reset HEAD filename.md

# Undo last commit (keep changes)
git reset --soft HEAD~1

# Undo last commit (discard changes) ⚠️ DANGEROUS!
git reset --hard HEAD~1

# Revert a commit (creates new commit)
git revert <commit-hash>
```

### Stash Changes

```bash
# Save current changes temporarily
git stash

# Save with message
git stash save "WIP: adding new section"

# List all stashes
git stash list

# Apply last stash
git stash pop

# Apply specific stash
git stash apply stash@{0}

# View stash contents
git stash show -p stash@{0}

# Delete specific stash
git stash drop stash@{0}

# Delete all stashes
git stash clear
```

### Remote Management

```bash
# View remotes
git remote -v

# Add remote
git remote add origin https://github.com/user/repo.git

# Change remote URL
git remote set-url origin https://github.com/user/new-repo.git

# Remove remote
git remote remove origin

# Fetch from remote (no merge)
git fetch origin

# Pull from remote (fetch + merge)
git pull origin main

# Pull with rebase
git pull --rebase origin main
```

---

## 🚨 Common Issues & Fixes

### "Permission denied" Error

```bash
# Solution 1: Use SSH instead of HTTPS
git remote set-url origin git@github.com:YOUR_USERNAME/fastapi-chaos-guide.git

# Solution 2: Generate and add SSH key
ssh-keygen -t ed25519 -C "your.email@example.com"
# Then add ~/.ssh/id_ed25519.pub to GitHub:
# GitHub → Settings → SSH and GPG keys → New SSH key
```

### "Rejected - non-fast-forward" Error

```bash
# Pull first, then push
git pull --rebase origin main
git push
```

### Merge Conflicts

```bash
# 1. Git marks conflicts in files with:
# <<<<<<< HEAD
# Your changes
# =======
# Their changes
# >>>>>>> branch-name

# 2. Open files and resolve conflicts manually

# 3. Remove conflict markers

# 4. Stage resolved files
git add .

# 5. Complete the merge
git commit -m "merge: resolve conflicts in chaos guide"

# 6. Push
git push
```

### Accidentally Committed Secrets

```bash
# ⚠️ If you committed .env or secrets, remove from history:

# Remove specific file from all history
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# Force push (⚠️ only if you're sure!)
git push origin --force --all

# Better solution: Rotate the secrets immediately!
```

---

## 📋 Complete .gitignore for This Project

```bash
# Create/update .gitignore
cat > .gitignore << 'EOF'
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
venv/
env/
ENV/
build/
dist/
*.egg-info/

# Virtual environments
venv/
env/
.venv/

# Environment files (NEVER COMMIT THESE!)
.env
.env.local
.env.production
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store

# Testing
.pytest_cache/
.coverage
htmlcov/
*.cover

# Logs
*.log
logs/

# Database
*.db
*.sqlite3

# OS
Thumbs.db
.DS_Store

# Temporary files
*.tmp
*.bak
*.swp
*~

# Don't ignore these (we want them in the repo)
!.gitignore
!.gitkeep
EOF
```

---

## 🎯 Quick Reference Cheat Sheet

| Command | Description |
|---------|-------------|
| `git init` | Initialize repository |
| `git status` | Check current status |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Commit changes |
| `git push` | Push to remote |
| `git pull` | Pull from remote |
| `git log --oneline` | View history |
| `git diff` | Show changes |
| `git branch` | List branches |
| `git checkout -b branch` | Create & switch branch |
| `git merge branch` | Merge branch |
| `git stash` | Save changes temporarily |
| `git remote -v` | View remotes |
| `git tag` | List tags |

---

## 🎉 All Done!

Your guide is now on GitHub! 🚀

### Next Steps:

1. ⭐ Star your own repository (why not?)
2. 📝 Add a description on GitHub
3. 🏷️ Add topics: `fastapi`, `python`, `testing`, `mcp`, `chaos`
4. 📄 Enable GitHub Pages (if you want a website)
5. 🎨 Add a repository social preview image
6. 📢 Share with the community!

---

## 💡 Pro Tips

1. **Commit Often** - Small, frequent commits are better than large ones
2. **Write Good Messages** - Future you will thank present you
3. **Use Branches** - Keep main stable, experiment in branches
4. **Pull Before Push** - Avoid conflicts by staying updated
5. **Don't Commit Secrets** - Use .gitignore and .env files
6. **Tag Releases** - Makes it easy to track versions
7. **Document Everything** - Good READMEs save lives

---

**Happy Git-ing! 🎊**

*"Commit early, commit often, but please write good commit messages!"*
