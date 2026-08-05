# Git-Collaboration-Practise

# Git & GitHub Training - Day 3

## 📅 Date
05 August 2026

## 🎯 Objective
To gain hands-on experience with advanced Git commands and understand real-world team collaboration workflows used in software development.

---

## Topics Covered

### 1. Branch Management
- Created new feature branches.
- Switched between branches.
- Understood why developers work on feature branches instead of `main`.

**Commands Practiced**
```bash
git checkout main
git checkout -b feature/branch-name
git branch
git switch
```

---

### 2. Working Directory, Staging Area & Repository

Learned the Git workflow:

```
Working Directory
      │
  git add
      ▼
Staging Area
      │
git commit
      ▼
Repository
```

**Commands**

```bash
git status
git add
git commit
git log --oneline
```

---

### 3. Viewing Changes

Compared file changes before and after staging.

**Commands**

```bash
git diff
git diff --staged
```

---

### 4. Undoing Changes

Learned different ways to undo modifications safely.

**Commands**

```bash
git restore filename
git restore --staged filename
```

---

### 5. Merge

Merged feature branches into the main branch.

**Command**

```bash
git merge branch-name
```

---

### 6. Merge Conflict

Created and resolved merge conflicts manually.

Learned Git conflict markers:

```text
<<<<<<< HEAD
=======
>>>>>>> branch-name
```

Resolved conflicts and completed the merge.

---

### 7. Git Stash

Temporarily saved unfinished work.

**Commands**

```bash
git stash
git stash list
git stash pop
```

---

### 8. Git Cherry-Pick

Copied a specific commit from one branch to another.

**Command**

```bash
git cherry-pick <commit-id>
```

---

### 9. Git Revert

Safely reversed a commit without rewriting Git history.

**Command**

```bash
git revert HEAD
```

---

### 10. Git Rebase

Updated the feature branch with the latest changes from `main`.

**Command**

```bash
git rebase main
```

---

### 11. Interactive Rebase

Cleaned commit history by squashing multiple commits into one.

**Command**

```bash
git rebase -i HEAD~2
```

---

### 12. Pull Request Workflow

Practiced the standard GitHub collaboration process.

Workflow:

```
Create Branch
      ↓
Make Changes
      ↓
Commit
      ↓
Push
      ↓
Create Pull Request
      ↓
Code Review
      ↓
Merge
      ↓
Delete Branch
```

---

## Key Learnings

- Importance of feature branches
- Difference between Merge and Rebase
- Handling merge conflicts
- Managing staged and unstaged changes
- Temporary work management using Git Stash
- Copying commits with Cherry-pick
- Safe rollback using Revert
- Clean commit history using Interactive Rebase
- Professional Pull Request workflow

---

## Git Commands Practiced

```bash
git branch
git checkout
git switch
git status
git add
git commit
git log
git diff
git diff --staged
git restore
git merge
git stash
git stash pop
git stash list
git cherry-pick
git revert
git rebase
git rebase -i
git push
git pull
git fetch
```

---

## Outcome

Successfully completed advanced Git and GitHub practice by simulating real-world software development workflows including branching, merging, conflict resolution, rebasing, stashing, reverting, cherry-picking, and Pull Request management.