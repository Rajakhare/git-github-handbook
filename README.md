# 🧠 Git & GitHub — The Complete Theory + Practice Guide

![Last Updated](https://img.shields.io/github/last-commit/Rajakhare/git-github-handbook)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Stars](https://img.shields.io/github/stars/Rajakhare/git-github-handbook?style=social)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

> A from-scratch, plain-language guide to how Git actually works — written so a beginner can understand it, and a daily user can come back to fix real errors fast.

Most Git guides are either a wall of commands with no explanation, or so theoretical you still can't fix your merge conflict at 2am. This one tries to do both: **understand *why* Git behaves the way it does**, and **have the exact fix ready when something breaks**.

⭐ If this helped you, consider starring the repo — it helps others find it too.

---

## Table of Contents

1. [What Git Actually Is (and why it exists)](#1-what-git-actually-is-and-why-it-exists)
2. [Git vs GitHub — they are not the same thing](#2-git-vs-github--they-are-not-the-same-thing)
3. [The Three (Four) Areas of Git — the core mental model](#3-the-three-four-areas-of-git--the-core-mental-model)
4. [What a Commit Really Is](#4-what-a-commit-really-is)
5. [Setup](#5-setup)
6. [Starting a Repository](#6-starting-a-repository)
7. [The Daily Loop — status, add, commit, push](#7-the-daily-loop--status-add-commit-push)
8. [Branches — what they really are under the hood](#8-branches--what-they-really-are-under-the-hood)
9. [Remotes, Fetch, Pull, Push — explained properly](#9-remotes-fetch-pull-push--explained-properly)
10. [Stash — theory + commands](#10-stash--theory--commands)
11. [Merge — theory + commands](#11-merge--theory--commands)
12. [Rebase — theory + commands](#12-rebase--theory--commands)
13. [Merge Conflicts — why they happen and how to resolve them](#13-merge-conflicts--why-they-happen-and-how-to-resolve-them)
14. [Undoing Things — reset vs revert vs restore](#14-undoing-things--reset-vs-revert-vs-restore)
15. [Inspecting History](#15-inspecting-history)
16. [Tags](#16-tags)
17. [Cherry-Pick](#17-cherry-pick)
18. [.gitignore](#18-gitignore)
19. [GitHub Pull Request Workflow](#19-github-pull-request-workflow)
20. [🔥 Common Errors and How to Fix Them](#20-common-errors-and-how-to-fix-them)
21. [Full Command Cheat Sheet](#21-full-command-cheat-sheet)

---

## 1. What Git Actually Is (and why it exists)

Git is a **version control system**. Strip away the jargon and it's really just this:

> Git is a tool that remembers every version of your project, so you can go back in time, work on multiple ideas at once without breaking each other, and combine work from multiple people without losing anything.

Before tools like Git, people did things like:
```
project_final.zip
project_final_v2.zip
project_final_v2_ACTUAL_FINAL.zip
project_final_v2_ACTUAL_FINAL_fixed.zip
```
Git replaces that entire mess with a system that tracks every change automatically, tells you exactly what changed and when, and lets multiple people work on the same project at the same time without emailing zip files around.

**Key idea:** Git doesn't store "files." It stores **snapshots** of your entire project at each point you tell it to (a commit). Each snapshot knows which snapshot came before it. String enough snapshots together and you get your project's entire history — a timeline you can walk forward, backward, or branch off of.

---

## 2. Git vs GitHub — they are not the same thing

This trips up almost every beginner, so let's be very clear:

- **Git** is the tool. It runs on your computer. It works completely offline. It has nothing to do with the internet.
- **GitHub** is a website (owned by Microsoft) that *hosts* Git repositories online, so you can back them up, share them, and collaborate with others. GitLab and Bitbucket are competitors that do the same job.

Think of it like this: **Git is like Microsoft Word** (the tool that lets you write and save versions of a document). **GitHub is like Google Drive** (a place to store that document online and share it with others). You could use Git your whole life and never touch GitHub — but GitHub becomes essential the moment you want to collaborate or have a cloud backup.

---

## 3. The Three (Four) Areas of Git — the core mental model

Everything confusing about Git becomes simple once you understand these four locations your code can live in:

```
┌─────────────────┐     git add      ┌────────────────┐     git commit     ┌─────────────────┐     git push     ┌─────────────────┐
│ Working Directory│ ───────────────▶ │  Staging Area   │ ─────────────────▶ │  Local Repository│ ────────────────▶ │ Remote Repository│
│  (your files,    │                  │  (aka "Index" — │                    │  (.git folder —   │                   │  (GitHub server)  │
│   what you edit) │ ◀─────────────── │   what's about  │                    │   your commit      │ ◀──────────────── │                   │
└─────────────────┘   git restore    │   to be saved)  │                    │   history)         │      git pull     └─────────────────┘
                                       └────────────────┘
```

1. **Working Directory** — the actual files on your disk, exactly as you see them in your editor right now. If you edit `app.js`, that change exists ONLY here until you tell Git about it.
2. **Staging Area (Index)** — a waiting room. When you run `git add file.js`, you're not saving anything permanently — you're just saying "include this file's current state in my NEXT commit." You can stage some changes and leave others out. This is what makes Git so precise: you control exactly what goes into each snapshot.
3. **Local Repository** — once you `git commit`, the staged snapshot becomes a permanent, unchangeable point in your project's history, stored in the hidden `.git` folder on your machine. This exists purely locally — no internet needed.
4. **Remote Repository** — a copy of your local repository hosted somewhere else (GitHub). `git push` sends your local commits there. `git pull` brings other people's commits down to you.

**Why the staging area exists (the part people usually skip understanding):** it lets you build a commit deliberately. Say you fixed a bug AND accidentally reformatted an unrelated file. You can `git add` only the bug-fix file, commit just that, and leave the formatting change for a separate commit later. Without staging, every commit would be all-or-nothing.

---

## 4. What a Commit Really Is

A commit is **not** "a copy of changed lines." A commit is a **complete snapshot** of your entire project at that moment, plus metadata:

- A unique ID (a SHA-1 hash, e.g. `a3f9c2e...`) — generated from the content itself, so identical content always produces the same hash
- A pointer to the **parent commit** (the snapshot before it) — this is literally what creates "history," like a linked list
- Author name, email, timestamp
- A commit message (your description of what changed)

Because each commit points to its parent, your project history is really a **chain of snapshots**, and a branch is just a **label pointing at one commit in that chain**. This is the single most important mental model in Git — once it clicks, branching, merging, and rebasing all make sense instantly.

```
A ─── B ─── C ─── D      <- main (a label pointing at D)
```

---

## 5. Setup

Run once per machine:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --list           # verify everything
```

**SSH setup (recommended — no password typing every push):**
```bash
ssh-keygen -t ed25519 -C "you@example.com"
cat ~/.ssh/id_ed25519.pub
# paste the output into GitHub → Settings → SSH and GPG Keys → New SSH Key
ssh -T git@github.com        # should say "Hi username! You've successfully authenticated"
```

---

## 6. Starting a Repository

```bash
git init                                   # turns current folder into a Git repo (creates a hidden .git folder)
git clone git@github.com:user/repo.git     # downloads an existing repo + its full history
git clone <url> my-folder-name             # clone into a custom folder name
```

**Theory:** `git init` creates the `.git` folder — this hidden folder IS the repository. Delete it, and Git forgets your project's entire history (your files remain, but all version tracking is gone). `git clone` does `init` + downloads all commits + sets up the remote connection (`origin`) automatically.

---

## 7. The Daily Loop — status, add, commit, push

```bash
git status                  # ALWAYS run this first — shows exactly what state you're in
git diff                    # shows unstaged changes, line by line (red = removed, green = added)
git diff --staged           # shows what's staged, about to be committed

git add file.txt            # stage one file
git add .                   # stage everything changed in current folder
git add -p                  # interactively choose which chunks (hunks) of a file to stage

git commit -m "Fix login validation bug"
git commit -am "message"    # shortcut: stage + commit ALL tracked (already-known) files — skips new files

git push                    # send local commits to the remote (upstream) branch
git push origin main        # explicit form: push to 'origin' remote, 'main' branch
git push -u origin feature/x   # first push of a NEW branch — sets up tracking so future `git push` just works
```

**Theory — commit messages matter more than people think.** A commit message is a note to your future self and your teammates. A good format:
```
type(scope): short summary (imperative mood, <50 chars)

Optional longer explanation: WHY this change was made,
not just what — the diff already shows what.
```
Common types: `feat` (new feature), `fix` (bug fix), `refactor`, `docs`, `chore`, `test`.

---

## 8. Branches — what they really are under the hood

**The beginner misconception:** people think a branch is a separate copy of the whole project. **It is not.** A branch is nothing more than a **small text file containing a commit hash** — a pointer, a sticky note pointing at one commit in the chain.

```
          E ─── F        <- feature/login (points at F)
         /
A ── B ── C ── D          <- main (points at D)
```

This is *why* branching in Git is instant and nearly free — creating a branch just writes a 40-character hash to a small file. It's not copying gigabytes of project files.

`HEAD` is a special pointer that tells Git "which branch (or commit) am I currently looking at." When you commit, HEAD's current branch pointer moves forward to the new commit automatically.

```bash
git branch                       # list local branches (current one has a *)
git branch -a                    # list local AND remote-tracking branches
git branch new-feature           # create a branch (does NOT switch to it)
git checkout new-feature         # switch to it
git checkout -b new-feature      # create + switch in one command
git switch new-feature           # modern alternative to checkout (recommended, clearer intent)
git switch -c new-feature        # modern alternative to checkout -b

git branch -m old-name new-name  # rename a branch
git branch -d feature/x          # delete a branch — SAFE, refuses if it has unmerged commits
git branch -D feature/x          # force-delete — even if unmerged (be careful, work can be lost)
git push origin --delete feature/x   # delete the branch on GitHub too
```

**Standard feature-branch workflow (industry standard):**
```bash
git checkout main
git pull origin main             # make sure you're starting from the latest
git checkout -b feature/payment-flow
# ... work, commit multiple times ...
git push -u origin feature/payment-flow
# open a Pull Request on GitHub for review
```

---

## 9. Remotes, Fetch, Pull, Push — explained properly

A **remote** is just a nickname for a repository URL hosted elsewhere. `origin` is the conventional name for "the main remote I cloned from," but it's just a label — you can add more.

```bash
git remote -v                          # list remotes and their URLs (fetch + push)
git remote add origin <url>            # attach a remote to a local repo
git remote add upstream <url>          # common when contributing to a fork — 'upstream' = original repo
```

**The critical distinction people get wrong:**

- `git fetch` → downloads new commits from the remote **but does not touch your working files or current branch**. It just updates Git's internal knowledge of "what does the remote look like now." 100% safe, never causes conflicts.
- `git pull` → does a `fetch` **AND THEN immediately merges (or rebases) those changes into your current branch**. This is where conflicts can appear.
- `git push` → uploads your local commits to the remote so others can see them.

```bash
git fetch origin                 # safe, just updates your knowledge of the remote
git pull origin main             # fetch + merge into current branch
git pull --rebase                # fetch + rebase instead of merge (cleaner, linear history)
git config --global pull.rebase true   # make rebase the default for all future pulls
```

**Why prefer `fetch` before `pull` when unsure:** if you're not sure what changed remotely, `git fetch` then `git log origin/main` lets you *see* incoming changes before merging them into your work — no surprises.

---

## 10. Stash — theory + commands

**The problem it solves:** You're mid-way through editing files (uncommitted, messy, not ready to commit) and suddenly need to switch branches — maybe to fix an urgent bug. Git won't let you switch branches if it would overwrite uncommitted changes that conflict. You don't want to commit half-finished work either. The stash is a **temporary shelf** to put your uncommitted changes on, so your working directory becomes clean, switch branches freely, then take the changes back off the shelf later.

```bash
git stash                       # shelves all tracked, uncommitted changes (staged + unstaged)
git stash -u                    # also shelves untracked (new) files
git stash save "wip: header refactor"    # shelve with a custom label to find it later

git stash list                  # see everything on the shelf: stash@{0} (most recent), stash@{1}, ...
git stash show -p stash@{0}     # preview the diff inside a stash without applying it

git stash pop                   # take the most recent stash OFF the shelf and apply it (removes from list)
git stash pop stash@{2}         # pop a specific one

git stash apply                 # apply a stash but LEAVE a copy on the shelf (useful for reusing on multiple branches)
git stash apply stash@{1}

git stash drop stash@{0}        # delete one specific stash without applying it
git stash clear                 # empty the entire shelf, permanently
```

**`pop` vs `apply` — the one thing to remember:** `pop` = apply + auto-delete. `apply` = apply + keep. Use `apply` if you think you might want that same stash applied to a *different* branch too.

**If a stash pop causes a conflict:** Git shows conflict markers exactly like a merge conflict (see §13). Resolve them, `git add` the files — but note the stash is *not* automatically removed from the list in this case, so run `git stash drop` yourself once you're satisfied.

---

## 11. Merge — theory + commands

**Theory:** Merging takes two diverging branches and combines their histories, creating a new **merge commit** that has *two* parents — one for each branch. This preserves the exact history of what happened, including the fact that two lines of work happened in parallel.

```
A ── B ── C ────── M       <- main (M is the merge commit, has 2 parents)
      \            /
       D ── E ── F         <- feature/x
```

```bash
git checkout main
git pull origin main
git merge feature/x         # merges feature/x INTO main (creates commit M above)
git merge --no-ff feature/x # force a merge commit even if a "fast-forward" was possible (keeps branch history visible)
git merge --abort           # bail out of an in-progress conflicted merge, return to pre-merge state
```

**Fast-forward merges:** if `main` hasn't moved at all since you branched off it, Git can just slide the `main` pointer forward to your branch's tip — no merge commit needed, because there was nothing to "combine." This is called a fast-forward merge.

---

## 12. Rebase — theory + commands

**Theory:** Rebasing takes your branch's commits, temporarily removes them, moves your branch's starting point ("base") to a new commit, and **replays** your commits one by one on top of that new base — generating brand new commits with new hashes, but the same content changes.

```
Before:
A ── B ── C ────────  main
      \
       D ── E         feature/x

After  git rebase main  (while on feature/x):
A ── B ── C ── D' ── E'      <- feature/x (D' and E' are NEW commits, replayed on top of C)
```

This produces a **clean, linear history** — as if you'd started your work AFTER the latest main changes, with no merge commit clutter.

```bash
git checkout feature/x
git rebase main                  # replay feature/x's commits on top of latest main

git rebase -i HEAD~5              # INTERACTIVE rebase — edit/reorder/squash your last 5 commits
```

Interactive rebase opens an editable list:
```
pick a1b2c3 Add login form
pick d4e5f6 Fix typo
pick g7h8i9 Add validation
```
Change `pick` to:
| Command | Effect |
|---|---|
| `r` / `reword` | keep the commit, but edit its message |
| `s` / `squash` | merge this commit into the one above, combine both messages |
| `f` / `fixup` | merge into the one above, but silently discard this message |
| `e` / `edit` | pause here so you can amend the commit's content |
| `d` / `drop` | delete this commit entirely |

This is how professional developers turn "12 messy WIP commits" into "2 clean, readable commits" before opening a Pull Request.

**During a rebase, if a conflict appears:**
```bash
# Git pauses mid-replay and shows the conflicted file
# 1. Open the file, resolve the conflict manually (see §13)
git add resolved-file.txt
git rebase --continue        # resume replaying the remaining commits

git rebase --abort            # give up entirely, return to exactly how things were before
git rebase --skip             # skip the current problematic commit entirely (rare, use carefully)
```

**⚠️ The Golden Rule of Rebase:** never rebase commits that other people have already pulled and built work on top of. Since rebase rewrites commit hashes, anyone who already has the old commits will get confusing duplicate/conflicting history. Safe to rebase your own local/feature branch before you've shared it (or before opening a PR). Risky/forbidden on shared branches like `main` or `develop`.

If you rebased a branch that was already pushed (e.g. updating a PR after cleanup), you must force-push:
```bash
git push --force-with-lease     # SAFER than --force: fails safely if remote has commits you don't have locally
```

**Merge vs Rebase — the actual decision:**
| Situation | Use |
|---|---|
| Bringing `main`'s latest changes into your shared/team branch | Merge |
| Cleaning up your own local commits before opening a PR | Rebase (interactive) |
| Keeping a linear, readable project history | Rebase |
| Need to preserve exact record of when branches diverged/joined | Merge |
| Branch is already shared with teammates | Merge (don't rebase it) |

---

## 13. Merge Conflicts — why they happen and how to resolve them

**Theory — why conflicts happen at all:** Git merges automatically by comparing line-by-line changes. If two branches changed *different* lines (even in the same file), Git merges them without asking you anything. A conflict only happens when **both branches changed the exact same lines** (or one branch deleted a file the other edited) — Git genuinely cannot know which version you want, so it stops and asks you.

When a conflict happens, Git inserts **conflict markers** directly into the file:

```
<<<<<<< HEAD
console.log("Hello from main branch");
=======
console.log("Hello from feature branch");
>>>>>>> feature/x
```

- Everything between `<<<<<<< HEAD` and `=======` is **your current branch's version**
- Everything between `=======` and `>>>>>>> feature/x` is **the incoming branch's version**

**Resolution steps (every single time):**
1. Run `git status` — it lists every file still "unmerged" (in conflict).
2. Open each conflicted file. Find every `<<<<<<<` block.
3. Decide: keep your version, keep theirs, or hand-write a version that combines both correctly.
4. **Delete the markers themselves** (`<<<<<<<`, `=======`, `>>>>>>>`) — leaving them in is a very common beginner mistake that breaks the code silently.
5. Stage the now-resolved file:
   ```bash
   git add resolved-file.txt
   ```
6. Finish the operation:
   ```bash
   git commit                 # if you were doing a `git merge` (message is pre-filled, just save)
   git rebase --continue       # if you were doing a `git rebase`
   ```

**Escape hatches:**
```bash
git merge --abort            # cancel an in-progress merge, revert to exactly pre-merge state
git rebase --abort           # cancel an in-progress rebase, revert to exactly pre-rebase state
git checkout --ours file.txt     # forcefully take YOUR entire version of a conflicted file
git checkout --theirs file.txt   # forcefully take THEIR entire version of a conflicted file
```

**Reduce future conflicts (real advice, not just commands):**
- Pull/rebase from `main` frequently — the longer a branch diverges, the more conflicts pile up.
- Keep commits and PRs small and focused — smaller diffs = fewer overlapping lines = fewer conflicts.
- Communicate with teammates if you're both editing the same file/section.

**Visual (GUI) merge tool**, if markers get overwhelming:
```bash
git config --global merge.tool vscode
git mergetool
```

---

## 14. Undoing Things — reset vs revert vs restore

This section exists because "how do I undo X" is the single most common Git question. Three different commands exist because "undo" means different things depending on WHERE the mistake lives.

```bash
git restore file.txt                 # undo UNSTAGED changes in a file (working directory → back to last commit)
git restore --staged file.txt        # unstage a file — moves it OUT of staging, keeps the edits in your working dir

git commit --amend -m "new message"  # rewrite the LAST commit's message
git commit --amend --no-edit         # add currently staged changes into the last commit, keep the same message

git reset --soft HEAD~1    # undo last commit, but keep all changes STAGED (ready to re-commit differently)
git reset --mixed HEAD~1   # undo last commit, keep changes but UNSTAGED (this is the default if you omit the flag)
git reset --hard HEAD~1    # undo last commit AND discard the changes completely — DESTRUCTIVE, no confirmation

git revert <commit-hash>   # create a brand-new commit that reverses a previous commit's changes — SAFE for shared history
```

**Theory — why `revert` exists separately from `reset`:** `reset` rewrites history by literally moving the branch pointer backward — if you've already pushed and someone else pulled those commits, you've now created a mismatch. `revert` instead adds a NEW commit on top that undoes the old one — history stays intact and linear for everyone, which is why `revert` is the correct choice for anything already pushed/shared, while `reset` is fine for purely local, unpushed mistakes.

```bash
git reflog                 # shows EVERY movement of HEAD — your safety net, even after a `reset --hard`
git reset --hard <hash-from-reflog>   # recover a "lost" commit — nothing in Git is truly gone until garbage collected
```

**Remember `git reflog` above everything else in this section.** It has saved more developers than any other single command — if you ever think you've "lost" work, this is where to look first.

---

## 15. Inspecting History

```bash
git log                              # full commit history, most recent first
git log --oneline                    # condensed, one commit per line
git log --oneline --graph --all      # VISUAL branch/merge graph — extremely useful for understanding what happened
git log -p -- file.txt               # every historical change made to one specific file
git log --author="Name"              # filter by author
git blame file.txt                    # shows which commit last touched each line — great for "who wrote this and why"
git show <commit-hash>                # full diff introduced by one specific commit
```

---

## 16. Tags

**Theory:** a tag is like a branch, except it never moves — a permanent bookmark on one exact commit, typically used to mark release versions (`v1.0.0`, `v2.3.1`).

```bash
git tag v1.0.0                          # lightweight tag — just a name on a commit
git tag -a v1.0.0 -m "Release 1.0.0"    # annotated tag — includes message, author, date (preferred for real releases)
git push origin v1.0.0                  # push one tag
git push origin --tags                  # push all local tags
git tag -d v1.0.0                       # delete a tag locally
git push origin --delete v1.0.0         # delete a tag on the remote too
```

---

## 17. Cherry-Pick

**Theory:** sometimes you want just ONE specific commit from another branch, not the whole branch. Cherry-pick copies a single commit's changes and applies them as a new commit on your current branch.

```bash
git cherry-pick <commit-hash>       # apply that one commit onto your current branch
git cherry-pick -n <commit-hash>    # apply the changes but don't auto-commit (stage only, for further edits)
```

---

## 18. .gitignore

**Theory:** some files should never be tracked — dependency folders, secrets, build output, OS junk files. `.gitignore` tells Git to simply pretend these don't exist.

```gitignore
node_modules/
.env
*.log
dist/
build/
.DS_Store
*.pyc
__pycache__/
```

If a file is **already tracked** before you add it to `.gitignore`, the ignore rule won't remove it — you have to explicitly untrack it first:
```bash
git rm -r --cached folder/    # stop tracking, keep the actual files on disk, then commit
```

---

## 19. GitHub Pull Request Workflow

A Pull Request (PR) is GitHub's mechanism for proposing that your branch's changes be reviewed and merged into another branch (usually `main`).

```bash
gh pr create --base main --head feature/x --title "Add payment flow" --body "Description here"
gh pr checkout 123        # pull someone else's PR down to your machine to test it locally
gh pr view 123 --web       # open the PR in your browser
gh pr merge 123 --squash   # merge via CLI (requires GitHub CLI, `gh`, installed)
```

**Standard lifecycle:**
1. `git checkout -b feature/x` from an up-to-date `main`
2. Commit work as you go, `git push -u origin feature/x`
3. Open the PR on GitHub (or `gh pr create`)
4. Reviewers comment → you commit fixes → `git push` (PR updates automatically)
5. If `main` has moved on, bring your branch up to date: `git rebase main` (clean history) or `git merge main` (safer for shared branches)
6. Merge (your team decides: merge commit / squash / rebase-merge) → delete the branch

---

## 20. 🔥 Common Errors and How to Fix Them

This is the section to come back to whenever something breaks.

### `fatal: not a git repository (or any of the parent directories)`
**Cause:** you're running a git command outside of a folder that has been `git init`'d or `git clone`'d.
**Fix:** `cd` into the correct project folder, or run `git init` if this should be a new repo.

---

### `error: failed to push some refs to '...'`
**Cause:** the remote branch has commits you don't have locally (someone else pushed first).
**Fix:**
```bash
git pull --rebase origin main    # bring their commits in first, replay yours on top
git push
```

---

### `CONFLICT (content): Merge conflict in file.txt`
**Cause:** normal — two branches changed the same lines. Not an error, just Git asking for your decision.
**Fix:** see [§13 Merge Conflicts](#13-merge-conflicts--why-they-happen-and-how-to-resolve-them) — open the file, resolve markers, `git add`, then `git commit` or `git rebase --continue`.

---

### `error: Your local changes to the following files would be overwritten by checkout`
**Cause:** you have uncommitted changes that conflict with what the branch you're switching to would bring in.
**Fix — pick one:**
```bash
git stash              # shelve your changes temporarily
git checkout other-branch
git stash pop           # bring them back later

# OR, if you don't want the changes at all:
git checkout -- file.txt      # discard changes to that file
```

---

### `fatal: refusing to merge unrelated histories`
**Cause:** you're trying to merge two repositories/branches that don't share a common commit ancestor (common when initializing a repo both locally AND on GitHub separately).
**Fix:**
```bash
git pull origin main --allow-unrelated-histories
```

---

### Stuck in "detached HEAD" state
**Message:** `You are in 'detached HEAD' state...`
**Cause:** you checked out a specific commit hash or tag directly instead of a branch — you're no longer "on" any branch, so new commits here can easily get lost.
**Fix:**
```bash
git checkout -b temp-branch-name   # immediately create a branch here to save your place
# OR, if you just wanted to look around and made no changes:
git checkout main                  # simply return to your branch
```

---

### `Your branch is ahead of 'origin/main' by N commits`
**Meaning:** not an error — informational. You have local commits not yet pushed.
**Fix:** `git push`

### `Your branch is behind 'origin/main' by N commits`
**Meaning:** the remote has commits you don't have yet.
**Fix:** `git pull`

### `Your branch and 'origin/main' have diverged`
**Meaning:** both sides have commits the other doesn't — a merge or rebase is needed to reconcile.
**Fix:**
```bash
git pull --rebase        # cleanest option, replays your commits on top
# or
git pull                 # creates a merge commit instead
```

---

### `fatal: The current branch has no upstream branch`
**Cause:** this is the first time you're pushing a new local branch — Git doesn't know which remote branch to link it to yet.
**Fix:**
```bash
git push -u origin your-branch-name
```
(after this, plain `git push` will work on this branch forever)

---

### `error: cannot pull with rebase: You have unstaged changes`
**Cause:** you tried to `git pull --rebase` with dirty (uncommitted) working directory.
**Fix:**
```bash
git stash
git pull --rebase
git stash pop
```

---

### Accidentally committed to the wrong branch
**Fix:**
```bash
git reset --soft HEAD~1      # undo the commit, keep the changes staged
git stash                     # shelve the changes
git checkout correct-branch
git stash pop
git commit -m "message"
```

---

### Need to undo a commit that's already been pushed and shared
**Do NOT use `reset --hard` + force-push on shared branches.** Use:
```bash
git revert <commit-hash>
git push
```
This is safe — it adds a new commit undoing the old one, without rewriting history others rely on.

---

### `error: src refspec main does not match any`
**Cause:** trying to push a branch name that doesn't exist locally yet (often happens on a brand-new repo with zero commits).
**Fix:** make sure you've committed at least once (`git commit -m "initial commit"`) before pushing, and confirm your branch name with `git branch`.

---

### Permission denied (publickey) when pushing/pulling over SSH
**Cause:** SSH key isn't set up or not added to your GitHub account.
**Fix:**
```bash
ssh -T git@github.com          # test — read the error message it gives
# if it fails, generate + add a key (see §5 Setup)
```

---

### Merge conflict markers left in the file by mistake, breaking the code
**Cause:** forgot to delete `<<<<<<<`, `=======`, `>>>>>>>` after resolving.
**Fix:** search the whole file/project for these strings and remove them, then re-add and commit:
```bash
grep -rn "<<<<<<<" .
```

---

## 21. Full Command Cheat Sheet

```bash
# ── SETUP ──────────────────────────────
git config --global user.name "Name"
git config --global user.email "email"
git init / git clone <url>

# ── DAILY LOOP ─────────────────────────
git status
git add . / git add -p
git commit -m "message"
git pull --rebase
git push

# ── BRANCHING ──────────────────────────
git branch
git checkout -b <branch>
git switch <branch>
git branch -d <branch>
git push origin --delete <branch>

# ── STASH ──────────────────────────────
git stash / git stash -u
git stash list
git stash pop / git stash apply
git stash drop / git stash clear

# ── MERGE ──────────────────────────────
git merge <branch>
git merge --no-ff <branch>
git merge --abort

# ── REBASE ─────────────────────────────
git rebase main
git rebase -i HEAD~n
git rebase --continue / --abort / --skip
git push --force-with-lease

# ── CONFLICTS ──────────────────────────
git status                        # find conflicted files
# manually remove <<<<<<< ======= >>>>>>> markers
git add <file>
git commit                        # or: git rebase --continue

# ── UNDO ───────────────────────────────
git restore <file>
git restore --staged <file>
git commit --amend -m "new msg"
git reset --soft HEAD~1
git reset --hard HEAD~1           # destructive
git revert <hash>                 # safe for shared history
git reflog                        # recovery net

# ── HISTORY ────────────────────────────
git log --oneline --graph --all
git diff / git diff --staged
git blame <file>
git show <hash>

# ── REMOTES ─────────────────────────────
git remote -v
git fetch origin
git remote add origin <url>

# ── TAGS ────────────────────────────────
git tag -a v1.0.0 -m "Release"
git push origin --tags

# ── CHERRY-PICK ─────────────────────────
git cherry-pick <hash>
```

---

## Final Habits Worth Building

- **`git status` is your compass.** Run it constantly. It always tells you what state you're in and often literally suggests the next command.
- **Commit small and often.** Small commits are easier to understand, revert, cherry-pick, and rebase.
- **Never rebase a branch other people already have commits on top of.** Rebase locally, before sharing.
- **Use `--force-with-lease`, never plain `--force`**, when you must overwrite remote history — it protects you from accidentally erasing someone else's work.
- **`git reflog` before you panic.** Almost nothing in Git is truly, unrecoverably gone.
- **Read conflict markers carefully before deleting them** — that's the one manual step Git can't do for you, because only you know which version is actually correct.

---

## 🤝 Contributing

Found an error, an outdated command, or hit a Git error not covered here? PRs and issues are welcome — this guide gets better the more real-world errors get added to it.

1. Fork the repo
2. Add your fix/section
3. Open a PR with a short description of what you added

## 📄 License

This guide is released under the [MIT License](LICENSE) — free to use, copy, and share.
---

*This guide is meant to be kept as a living reference — update it with new commands/errors as you encounter them in real work.*
