# Learn about Git and GitHub

## What is Git?
- Distributed version control system for tracking changes in source code.
- Local history, branching, merging, and offline workflows.

## What is GitHub?
- Cloud platform that hosts Git repositories.
- Adds collaboration features: pull requests, issues, code review, Actions, packages.

## Why use them?
- Track history and revert mistakes.
- Branch for features and merge safely.
- Collaborate with others and review code.
- CI/CD, issue tracking, and project management.

## Basic workflow
1. Initialize or clone
    - git init
    - git clone <repo-url>
2. Work locally
    - git checkout -b feature/name
    - edit files
3. Stage and commit
    - git add <file>
    - git commit -m "Short, descriptive message"
4. Push and open PR
    - git push origin feature/name
    - Open a pull request on GitHub
5. Review and merge, then pull latest
    - git checkout main
    - git pull

## Common commands (cheat sheet)
- git status — show current state
- git diff — view changes
- git add <file|.> — stage changes
- git commit -m "msg" — commit staged changes
- git log --oneline --graph — compact history
- git branch — list branches
- git checkout <branch> — switch branch
- git checkout -b <name> — create + switch
- git merge <branch> — merge branch into current
- git rebase <branch> — rebase current onto branch
- git remote -v — show remotes
- git push / git pull — sync with remote

## Branching strategy (simple)
- main (or master): production-ready
- develop: integration of features (optional)
- feature/*: individual feature branches
- hotfix/*: urgent fixes to main

## Collaboration tips
- Commit small, focused changes.
- Write clear commit messages.
- Use pull requests for discussion and review.
- Keep branches short-lived.
- Rebase before merging to keep history clean (use tactfully).

## Getting started (quick)
1. Install Git: https://git-scm.com/
2. Configure:
    - git config --global user.name "Your Name"
    - git config --global user.email "you@example.com"
3. Create GitHub account and a repository.
4. Add remote:
    - git remote add origin <repo-url>
5. Push initial commit:
    - git push -u origin main

## Further learning
- Official docs: git-scm.com/docs
- GitHub Guides: https://docs.github.com/
- Interactive tutorials: try.github.io, learngitbranching.js.org

## Example README starter
```markdown
# Project Title

Short description.

## Setup
git clone <repo-url>
cd repo
npm install

## Contributing
Create a branch, commit, push, and open a PR.
```

Keep practicing with small projects and use GitHub to collaborate and learn review workflows.