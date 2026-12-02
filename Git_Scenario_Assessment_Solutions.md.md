# Git Scenario-Based Assessment — Solutions

**Git version:** 2.28 or later  
**Default branch:** `main`  
**Remote:** `origin`

> Run each question in the repository described by that question. These are command-line answers; replace example names/paths only when your actual repository differs.

## Part 1 — Git Fundamentals

### Q1 — Starting version control
```bash
git init -b main
git status
```

### Q2 — Configure identity and first commit
```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

### Q3 — Commit only finished work
```bash
git add attendance.py report.py
git commit -m "Add attendance report"
git status
```
`notes.txt` is not staged, so it remains modified and uncommitted.

### Q4 — Clone into a chosen folder
```bash
git clone https://github.com/techsoft/inventory-system.git inventory
cd inventory
git log --oneline
```

### Q5 — Publish a local project to GitHub
```bash
git remote add origin git@github.com:karthik/library-app.git
git push -u origin main
git remote -v
```

### Q6 — Sync after a rejected push
```bash
git fetch origin
git log --oneline main..origin/main
git merge origin/main
git push origin main
```
The log command reviews commits on `origin/main` that are not yet in local `main`. The scenario says the merge completes without conflicts.

### Q7 — Ignore secrets and build/log files, but keep `audit.log`
Put this in `.gitignore`:
```gitignore
config.env
build/
debug.log
error.log
```
Then run:
```bash
git status
git add .gitignore main.c utils.c audit.log
git commit -m "Add source files and gitignore"
```
Do not add a general `*.log` pattern, because `audit.log` must remain trackable.

### Q8 — Stop tracking an already committed password file
```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```
`.gitignore` prevents untracked files from being added in the future; it does not automatically untrack a file already in Git's index. Rahul must immediately rotate/change the exposed database password (and review access/logs); removing the file from the latest commit does not erase it from earlier Git history.

### Q9 — Change HTTPS remote to SSH
```bash
ssh-keygen -t ed25519 -C "rahul@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```
Copy the displayed public key into GitHub → Settings → SSH and GPG keys → New SSH key. Then test and update the remote:
```bash
ssh -T git@github.com
git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
```
Accept GitHub's host authenticity prompt only after verifying the fingerprint against GitHub's published SSH key fingerprints.

### Q10 — Amend the last local commit
```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```
Amending replaces the latest commit with a new commit, changing its ID. Avoid doing this to a commit already pushed to a shared branch because rewriting published history can disrupt teammates' copies and require a coordinated history repair.

## Part 2 — Branching and Merging

### Q11 — Create and switch to a feature branch
```bash
git switch -c feature/search
git branch --show-current
git branch
```

### Q12 — Rename and delete branches
```bash
git branch -m featur/login feature/login
git branch -d feature/signup
git push origin --delete feature/signup
```
`-d` safely refuses to delete the local branch if it has unmerged work.

### Q13 — Fast-forward merge only
```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph --all
```

### Q14 — Force a merge commit
```bash
git switch main
git merge --no-ff -m "Merge feature/reports into main" feature/reports
git log --oneline --graph --all
```

### Q15 — Resolve a merge conflict
Start the merge and identify conflicted files:
```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```
After the merge attempt, edit `index.html` so the conflicting section contains only:
```html
<title>TechSoft Student Portal</title>
```
Remove all `<<<<<<<`, `=======`, and `>>>>>>>` markers. Then complete the merge:
```bash
git add index.html
git commit
```

### Q16 — Cancel a merge in progress
```bash
git diff --name-only --diff-filter=U
git merge --abort
git status
```

### Q17 — Rebase a feature branch, then fast-forward merge
```bash
git switch feature/profile
git rebase main
git log --oneline --graph --all
git switch main
git merge --ff-only feature/profile
```

### Q18 — Resolve a conflict during rebase
Edit `pricing.c` so the final line is:
```c
#define DISCOUNT_RATE 15
```
Then run:
```bash
git add pricing.c
git rebase --continue
```
To cancel the rebase instead:
```bash
git rebase --abort
```

### Q19 — Update a shared feature branch without rewriting its history
**Decision:** Merge `main` into `feature/api`; do not rebase. The branch has already been pushed and is being used by teammates, so rebasing would rewrite commits they may already have. A merge preserves the existing shared commit history.

```bash
git fetch origin
git merge origin/main
git push origin feature/api
```
If conflicts occur, resolve them, stage the resolved files, complete the merge commit, and then push.

### Q20 — Release-week feature workflow
Start from the up-to-date `main` branch:
```bash
git switch main
git switch -c feature/invoice
```
Edit `invoice.c` to implement the invoice feature, then:
```bash
git add invoice.c
git commit -m "Add invoice generation"
git fetch origin
git merge origin/main
```
When the expected conflict occurs, edit `invoice.c` to preserve both the feature changes and the teammate's changes, remove conflict markers, and check the result. Then:
```bash
git add invoice.c
git commit
git push -u origin feature/invoice
git switch main
git pull --ff-only origin main
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice
git push origin main
git branch -d feature/invoice
git push origin --delete feature/invoice
```
The exact combined code in `invoice.c` depends on the two developers' actual edits; the assessment does not provide those code lines, so they cannot be written in advance.

---

## Suggested GitHub repository layout

```text
git-scenario-based-assessment/
├── README.md
└── Git_Scenario_Assessment_Solutions.md
```

## Publish this work to GitHub

1. On GitHub, create a **new empty repository** (for example, `git-scenario-based-assessment`). Do not initialise it with a README if you plan to push the local files below.
2. On your computer, create a folder named `git-scenario-based-assessment`.
3. Save this solution as `Git_Scenario_Assessment_Solutions.md` inside that folder.
4. Create a `README.md` with a short project description, for example:

```markdown
# Git Scenario-Based Assessment

Solutions to 20 scenario-based questions covering Git fundamentals, branching, merging, rebasing, and conflict resolution.

## Files
- `Git_Scenario_Assessment_Solutions.md` — answers and command sequences for Q1–Q20.
```

5. Open a terminal in that folder and run (replace `YOUR-USERNAME` with your GitHub username and `REPO-NAME` with the repository name you created):

```bash
git init -b main
git add README.md Git_Scenario_Assessment_Solutions.md
git commit -m "Add Git scenario assessment solutions"
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

6. Refresh the GitHub repository page. You should see both files.

### Before submitting
- Check that the repository is public if your instructor requires public access.
- Open the Markdown file on GitHub and verify its formatting.
- Never upload passwords, API keys, `.env` files, or private SSH keys.
- If your instructor requires answers in the original Word document, copy these answers into that document too and upload the completed document as an additional file.
