# Git-commands-
| # | Command | What It Does |
|---|---|---|
| 1 | git init | Initializes a new local Git repository in the current directory. |
| 2 | git clone <repo-url> | Downloads an existing remote repository and its full commit history to your machine. |
| 3 | git status | Shows modified, staged, and untracked files in your working directory. |
| 4 | git add . | Stages all modified and new files in the current directory for the next commit. |
| 5 | git commit -m "Commit message" | Saves staged changes to local history with a descriptive message. |
| 6 | git pull origin <branch> | Fetches changes from the remote branch and merges them into your current branch. |
| 7 | git push origin <branch> | Uploads your local commits to the specified remote branch. |
| 8 | git branch | Lists all local branches and highlights the active branch. |
| 9 | git checkout -b <branch-name> | Creates a new branch and switches to it immediately. |
| 10 | git switch <branch-name> | Switches to an existing branch (modern alternative to git checkout). |
| 11 | git merge <branch-name> | Combines changes from the specified branch into your active branch. |
| 12 | git log --oneline | Displays a compact, one-line-per-commit history of the current branch. |
| 13 | git diff | Shows line-by-line unstaged changes between your working directory and the last commit. |
| 14 | git stash | Temporarily shelves uncommitted changes so you can work on a clean directory. |
| 15 | git stash pop | Re-applies the most recently stashed changes and removes them from the stash list. |
| 16 | git remote -v | Lists the remote repository URLs linked to your local repository. |
| 17 | git fetch --all | Downloads updates from all configured remotes without modifying your working files. |
| 18 | git restore <file> | Discards uncommitted changes in a specific file, reverting it to the last commit. |
| 19 | git reset --soft HEAD~1 | Undoes the last commit while keeping all changes staged in your working directory. |
| 20 | git revert <commit-hash> | Creates a new commit that safely reverses the changes made by a specific past commit. |
