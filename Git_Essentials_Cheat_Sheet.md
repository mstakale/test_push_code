# Git Essentials — Quick Command Cheat Sheet

Just the core commands, in the order you use them.

---

## Start a repo
```bash
git init                     # turn the current folder into a git repo
git status                   # see what's changed / staged
```

## Stage & commit
```bash
git add .                    # stage ALL changes
git add app/main.py          # stage one file
git commit -m "message"      # save a snapshot of staged changes
```

## Connect to GitHub (first time only)
```bash
git remote add origin https://github.com/<username>/<repo>.git
git branch -M main
git push -u origin main      # first push (sets upstream)
```

## Push (every time after)
```bash
git push                     # send commits to GitHub
```

## Check things
```bash
git status                   # what's changed
git log --oneline            # commit history (compact)
git diff                     # unstaged changes
git remote -v                # show connected remotes
```

## Branches
```bash
git branch                   # list branches
git checkout -b feature-x    # create + switch to new branch
git checkout main            # switch back to main
git merge feature-x          # merge feature-x into current branch
git push -u origin feature-x # push a new branch to GitHub
```

## Pull (get latest from GitHub)
```bash
git pull                     # fetch + merge remote changes
```

## Clone an existing repo
```bash
git clone https://github.com/<username>/<repo>.git
```

---

## The typical loop
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<username>/<repo>.git
git branch -M main
git push -u origin main

# then repeat as you work:
git add .
git commit -m "..."
git push
```

---

## The 6 commands you'll use most
```bash
git status
git add .
git commit -m "message"
git push
git branch
git checkout -b <name>
```
