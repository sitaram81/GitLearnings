# 🛠️ Git Command Reference

## ⚙️ Configuration
| Command | Description |
|---------|-------------|
| `git config --global user.name "Your Name"` | Set author name for all repos |
| `git config --global user.email "your@email.com"` | Set author email for all repos |
| `git config --list` | View all config settings |

---

## 📂 Repository Setup
| Command | Description |
|---------|-------------|
| `git init` | Initialize a new repo in current folder |
| `git clone <url>` | Copy remote repo locally |

---

## 📌 Staging
| Command | Description |
|---------|-------------|
| `git add <filename>` | Stage specific file |
| `git add .` | Stage all tracked changes |
| `git add -A` | Stage all changes (new, modified, deleted) |
| `git add -u` | Stage modified & deleted files only |

---

## 📝 Commit
| Command | Description |
|---------|-------------|
| `git commit -m "message"` | Commit staged changes |
| `git commit` | Opens editor for commit message |
| `git commit -am "message"` | Stage tracked files + commit |
| `git commit --amend -m "new message"` | Modify last commit |

---

## 🔍 View / Inspect
| Command | Description |
|---------|-------------|
| `git status` | Show repo state |
| `git log` | Full commit history |
| `git log --oneline` | Compact history |
| `git log -2` | Last 2 commits |
| `git log <commitID>` | Show details of commit |
| `git log -- <filename>` | History of a file |
| `git diff` | Changes not staged |
| `git diff --staged` | Changes staged but not committed |
| `git diff <commit1> <commit2>` | Compare commits |
| `git diff HEAD~1 HEAD` | Compare last commit with previous |

---

## ♻️ Restore / Reset
| Command | Description |
|---------|-------------|
| `git restore <filename>` | Discard changes in file |
| `git restore --staged <filename>` | Unstage file |
| `git checkout <commitID>` | Move to specific commit (detached HEAD) |
| `git checkout main` | Switch back to main branch |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --hard HEAD~1` | Undo last commit, discard changes |

---

## 🌿 Branching
| Command | Description |
|---------|-------------|
| `git branch <branchname>` | Create branch |
| `git switch <branchname>` | Switch branch (modern) |
| `git checkout <branchname>` | Switch branch (legacy) |
| `git checkout -b <branchname>` | Create + switch branch |
| `git branch -d <branchname>` | Delete branch (safe) |
| `git branch -D <branchname>` | Force delete branch |
| `git branch -v` | Show branches with last commit |
| `git branch --no-merged` | Show unmerged branches |
| `git branch -r` | Show remote branches |

---

## 🔀 Merge
| Command | Description |
|---------|-------------|
| `git merge <branchname>` | Merge branch into current |
| `git merge --abort` | Cancel merge |

---

## 🌐 Remote
| Command | Description |
|---------|-------------|
| `git remote add origin <url>` | Link local repo to remote |
| `git remote -v` | Show remotes |
| `git push origin main` | Push changes to remote |
| `git push -u origin main` | Push + set upstream |
| `git push` | Push to default remote branch |
| `git fetch` | Download changes (no merge) |
| `git merge origin/main` | Merge fetched changes |
| `git pull` | Fetch + merge in one step |
| `git pull origin <branchname>` | Pull specific branch |

---

## 📦 Other
| Command | Description |
|---------|-------------|
| `git rm <filename>` | Remove file from repo + stage deletion |
| `git mv <old> <new>` | Rename/move file + stage change |
| `git tag <tagname>` | Create tag |
| `git tag -a v1.0 -m "release v1.0"` | Annotated tag |
| `git push origin --tags` | Push tags to remote |
| `git stash` | Save uncommitted changes temporarily |
| `git stash pop` | Reapply stashed changes |
| `git reflog` | Show all HEAD movements (safety net) |

---

