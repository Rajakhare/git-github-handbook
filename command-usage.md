# Git Command Reference — Definitions, Usage, Examples & Issue Handling

A single reference for every Git command you need in daily work. Each command follows the same format:

> **Definition** → what it does
> **Syntax** → how you write it
> **Example** → real usage with output
> **When to use it** → the actual scenario that calls for it
> **How to handle issues** → what breaks around this command, and the fix

---

## Table of Contents

1. [git init](#1-git-init)
2. [git clone](#2-git-clone)
3. [git config](#3-git-config)
4. [git status](#4-git-status)
5. [git add](#5-git-add)
6. [git commit](#6-git-commit)
7. [git diff](#7-git-diff)
8. [git log](#8-git-log)
9. [git branch](#9-git-branch)
10. [git checkout / git switch](#10-git-checkout--git-switch)
11. [git merge](#11-git-merge)
12. [git rebase](#12-git-rebase)
13. [git stash](#13-git-stash)
14. [git cherry-pick](#14-git-cherry-pick)
15. [git reset](#15-git-reset)
16. [git revert](#16-git-revert)
17. [git restore](#17-git-restore)
18. [git reflog](#18-git-reflog)
19. [git fetch](#19-git-fetch)
20. [git pull](#20-git-pull)
21. [git push](#21-git-push)
22. [git remote](#22-git-remote)
23. [git tag](#23-git-tag)
24. [git blame](#24-git-blame)
25. [git bisect](#25-git-bisect)
26. [git rm](#26-git-rm)
27. [git mv](#27-git-mv)
28. [.gitignore](#28-gitignore)
29. [Merge Conflict Markers — how to read and fix them](#29-merge-conflict-markers--how-to-read-and-fix-them)

---

## 1. git init

**Definition:** Initializes a new, empty Git repository in the current folder by creating a hidden `.git` directory. This folder is the entire repository — it stores all commits, branches, and configuration.

**Syntax:**
```bash
git init
git init <folder-name>
```

**Example:**
```bash
mkdir my-project && cd my-project
git init
# Output: Initialized empty Git repository in /path/my-project/.git/
```

**When to use it:** Starting a brand-new project from scratch, before it exists on GitHub.

**How to handle issues:**
- *Accidentally ran `git init` in the wrong folder / already has unrelated Git history:*
  ```bash
  rm -rf .git      # removes only Git tracking, files on disk are untouched
  ```
- *Ran `git init` inside a folder that's already inside another Git repo (nested repos):* Git allows this but it causes confusion — avoid nested `.git` folders unless intentionally using submodules.

---

## 2. git clone

**Definition:** Copies an existing remote repository to your local machine — creates the `.git` folder, downloads every commit/branch/tag, and automatically sets up a remote called `origin` pointing back to the source.

**Syntax:**
```bash
git clone <url>
git clone <url> <custom-folder-name>
git clone -b <branch> <url>
git clone --depth 1 <url>
```

**Example:**
```bash
git clone git@github.com:Rajakhare/git-github-handbook.git
cd git-github-handbook
```

**When to use it:** Joining an existing project, setting up a machine to work on a repo you already have access to.

**How to handle issues:**
- *Clone is very slow / repo is huge:* use a shallow clone for CI or quick inspection:
  ```bash
  git clone --depth 1 <url>     # only the latest commit, no full history
  ```
- *Permission denied (publickey):* your SSH key isn't set up or added to GitHub.
  ```bash
  ssh -T git@github.com     # test the connection, read the exact error
  ```
- *Cloned the wrong branch:*
  ```bash
  git checkout <correct-branch>
  ```

---

## 3. git config

**Definition:** Sets configuration values for Git — identity, editor, default behaviors — at three possible levels: `--system` (whole machine), `--global` (your user account), `--local` (this repo only).

**Syntax:**
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

**Example:**
```bash
git config --global user.name "Raj Akhare"
git config --global user.email "raj@example.com"
git config --global pull.rebase true
```

**When to use it:** Once per machine (identity setup), and any time you want to change default Git behavior (like making rebase the default pull strategy).

**How to handle issues:**
- *Commits show the wrong name/email after the fact:*
  ```bash
  git commit --amend --author="Correct Name <correct@email.com>"   # for the last commit only
  # for many past commits, an interactive rebase with `edit` on each is needed — rare, be careful with pushed history
  ```
- *Config set locally but you wanted it global (or vice versa):* check with `git config --list --show-origin` to see exactly which file each setting came from.

---

## 4. git status

**Definition:** Compares three snapshots — your working directory, the staging area, and the last commit (HEAD) — and reports every difference: modified files, staged files, untracked files.

**Syntax:**
```bash
git status
git status -s      # short/compact format
```

**Example:**
```bash
git status
# On branch feature/login
# Changes not staged for commit:
#   modified:   app.js
# Untracked files:
#   new-file.txt
```

**When to use it:** Constantly. Before every add/commit, after every checkout, whenever you're unsure what state you're in. This should be your default reflex command.

**How to handle issues:**
- *Shows files as modified that you didn't touch:* likely line-ending differences (CRLF vs LF) — check `git config core.autocrlf`.
- *Shows "unmerged paths" unexpectedly:* you're mid-conflict from a merge/rebase/stash-pop — resolve before doing anything else (see §29).

---

## 5. git add

**Definition:** Moves changes from the working directory into the staging area (index) — a draft of what will go into the next commit. Staging does not save anything permanently; only `git commit` does that.

**Syntax:**
```bash
git add <file>
git add .
git add -p           # interactively choose specific hunks/chunks to stage
git add -A           # stage everything including deletions
```

**Example:**
```bash
git add app.js
git add -p
# Git shows each changed hunk and asks: Stage this hunk [y,n,q,a,d,s,e,?]?
```

**When to use it:** Any time before committing — the deliberate step that lets you control exactly what goes into each commit, instead of committing everything blindly.

**How to handle issues:**
- *Staged the wrong file:*
  ```bash
  git restore --staged wrong-file.txt
  ```
- *Want to stage only PART of a file's changes:*
  ```bash
  git add -p file.txt    # split into logical, reviewable commits instead of one giant one
  ```

---

## 6. git commit

**Definition:** Takes everything currently staged and permanently records it as a new commit object — a snapshot with a unique SHA-1 hash, a pointer to its parent commit, author info, timestamp, and your message.

**Syntax:**
```bash
git commit -m "message"
git commit -am "message"     # stage all tracked changes + commit in one step (skips new/untracked files)
git commit --amend -m "new message"
git commit --amend --no-edit
```

**Example:**
```bash
git commit -m "fix: correct null pointer in user auth check"
```

**When to use it:** After staging a logical, complete, reviewable chunk of work. Commit small and often — easier to revert, cherry-pick, and review.

**How to handle issues:**
- *Forgot to include a file in the last commit (not yet pushed):*
  ```bash
  git add forgotten-file.txt
  git commit --amend --no-edit
  ```
- *Wrong commit message:*
  ```bash
  git commit --amend -m "correct message"
  ```
- *Accidentally committed to the wrong branch:*
  ```bash
  git branch correct-branch        # create a branch at current position (saves the commit)
  git reset --hard HEAD~1          # remove the commit from the current (wrong) branch
  git switch correct-branch        # your commit is safe here
  ```

---

## 7. git diff

**Definition:** Shows the exact line-by-line differences between two states — working directory vs staging area, staging vs last commit, or between any two commits/branches.

**Syntax:**
```bash
git diff                    # unstaged changes
git diff --staged           # staged changes not yet committed
git diff main..feature/x    # compare two branches
git diff HEAD~2 HEAD        # compare two points in history
```

**Example:**
```bash
git diff app.js
# - console.log("old line")
# + console.log("new line")
```

**When to use it:** Reviewing your own changes before staging/committing, or reviewing what a branch/PR actually changes before merging.

**How to handle issues:**
- *Diff output is huge/unreadable:* narrow it to one file: `git diff -- path/to/file.js`, or use `git diff --stat` for just a summary of files changed and line counts.

---

## 8. git log

**Definition:** Walks the commit graph starting from HEAD, following parent-commit pointers backward, displaying the full history.

**Syntax:**
```bash
git log
git log --oneline
git log --oneline --graph --all
git log -p -- file.txt
git log --author="Name"
```

**Example:**
```bash
git log --oneline --graph --all
# * a1b2c3 (HEAD -> main) Fix login bug
# * d4e5f6 Add validation
# * g7h8i9 Initial commit
```

**When to use it:** Understanding project history, seeing the branch/merge structure visually, investigating when a specific change was introduced.

**How to handle issues:**
- *Log is too noisy with merge commits:* `git log --no-merges` to hide them.
- *Need history of a file that was renamed:* `git log --follow -- newname.js`.

---

## 9. git branch

**Definition:** A branch is a lightweight, movable pointer to one commit (stored as a small file with a 40-character hash). `git branch` manages these pointers — listing, creating, renaming, deleting.

**Syntax:**
```bash
git branch
git branch -a                  # local + remote-tracking branches
git branch <name>               # create (doesn't switch)
git branch -m old new           # rename
git branch -d <name>            # delete (safe, refuses if unmerged)
git branch -D <name>            # force delete
```

**Example:**
```bash
git branch feature/payment
git branch -a
# * main
#   feature/payment
#   remotes/origin/main
```

**When to use it:** Starting new, isolated work without affecting `main` — every feature, fix, or experiment should live on its own branch.

**How to handle issues:**
- *Deleted a branch by mistake:*
  ```bash
  git reflog                      # find the last commit hash of the deleted branch
  git branch recovered-branch <hash>
  ```
- *Branch name has a typo:*
  ```bash
  git branch -m wrong-nmae correct-name
  ```

---

## 10. git checkout / git switch

**Definition:** Moves `HEAD` (and updates your working directory) to point at a different branch or commit. `git switch` is the modern, clearer-intent replacement for `checkout` when working with branches specifically (checkout also handles file restoration and detached commits, which made it confusingly overloaded).

**Syntax:**
```bash
git checkout <branch>
git checkout -b <new-branch>
git switch <branch>
git switch -c <new-branch>
```

**Example:**
```bash
git switch -c feature/payment-flow
# Switched to a new branch 'feature/payment-flow'
```

**When to use it:** Moving between branches, or starting a new one directly from your current position.

**How to handle issues:**
- *"Your local changes would be overwritten by checkout":* you have uncommitted changes conflicting with the target branch.
  ```bash
  git stash
  git switch other-branch
  git stash pop
  ```
- *Ended up in "detached HEAD" state:*
  ```bash
  git switch -c temp-branch    # anchor your current position immediately
  ```

---

## 11. git merge

**Definition:** Combines the history of another branch into your current branch. If your branch hasn't diverged (no new commits since branching), Git does a **fast-forward** (just moves the pointer, no new commit). If both sides have diverged, Git creates a **merge commit** with two parent pointers.

**Syntax:**
```bash
git merge <branch>
git merge --no-ff <branch>     # force a merge commit even if fast-forward is possible
git merge --abort
```

**Example:**
```bash
git switch main
git pull origin main
git merge feature/payment-flow
```

**When to use it:** Bringing a completed feature branch into `main`, or bringing `main`'s latest changes into a shared/team branch (safer than rebase in that case).

**How to handle issues:**
- *Merge conflict appears:* see §29 for the full resolution process.
- *Wrong merge, want to undo entirely:*
  ```bash
  git merge --abort          # only works while still mid-conflict
  git reset --hard HEAD~1    # if already completed, and not yet pushed
  ```

---

## 12. git rebase

**Definition:** Takes the commits unique to your branch, removes them temporarily, moves your branch's base to a new commit, then replays each commit on top one by one — generating new commits (new SHA hashes) with identical content changes. Produces a clean, linear history instead of a merge commit.

**Syntax:**
```bash
git rebase main
git rebase -i HEAD~5          # interactive: reorder, squash, reword, drop commits
git rebase --continue
git rebase --abort
git rebase --skip
```

**Example:**
```bash
git switch feature/payment-flow
git rebase main
# replays your commits on top of the latest main
```

**Interactive rebase example:**
```bash
git rebase -i HEAD~3
```
```
pick a1b2c3 Add payment form
squash d4e5f6 Fix typo
squash g7h8i9 Add validation
```
Result: 3 messy commits become 1 clean commit.

**When to use it:** Cleaning up your OWN local commits before opening a PR (squashing WIP commits, fixing messages), or keeping a linear project history. **Never rebase a branch other people have already pulled/built on** — it changes commit hashes and breaks their history.

**How to handle issues:**
- *Conflict during rebase:*
  ```bash
  # resolve markers in the conflicted file
  git add resolved-file.txt
  git rebase --continue
  # NOTE: this can repeat multiple times if several commits touch the same lines
  ```
- *Rebase went wrong, want to bail out completely:*
  ```bash
  git rebase --abort   # returns to exactly the state before you started
  ```
- *Already pushed, then rebased locally — push now fails:*
  ```bash
  git push --force-with-lease   # safe force-push: fails if remote has commits you don't have locally
  ```

---

## 13. git stash

**Definition:** Temporarily shelves uncommitted changes (working directory + optionally staged files), restoring your working directory to match the last commit — without requiring you to commit unfinished work.

**Syntax:**
```bash
git stash
git stash -u                    # include untracked files
git stash save "message"
git stash list
git stash pop                    # apply + remove most recent
git stash apply stash@{1}        # apply but keep it stored
git stash drop stash@{0}
git stash clear
```

**Example:**
```bash
git stash save "wip: payment form validation"
git switch main
git pull
git switch feature/payment-flow
git stash pop
```

**When to use it:** You have unfinished, uncommitted work and need to switch branches (e.g., for an urgent bug fix) without committing something half-done.

**How to handle issues:**
- *Stash pop causes a conflict:* resolve like a merge conflict, `git add` the file, then manually run `git stash drop` (a conflicted pop does not auto-remove the stash from the list).
- *Forgot which stash is which:*
  ```bash
  git stash list
  git stash show -p stash@{0}    # preview the diff before applying
  ```

---

## 14. git cherry-pick

**Definition:** Copies the changes from one specific commit (from anywhere in the repo's history) and applies them as a brand-new commit on your current branch.

**Syntax:**
```bash
git cherry-pick <commit-hash>
git cherry-pick -n <commit-hash>    # apply changes without auto-committing
git cherry-pick --continue          # after resolving a conflict
```

**Example:**
```bash
git switch hotfix/urgent
git cherry-pick a1b2c3d
# applies just that one commit's fix, without merging the whole source branch
```

**When to use it:** A specific fix exists on another branch (e.g. `develop`) and you need JUST that fix on a different branch (e.g. `hotfix`) without pulling in everything else from the source branch.

**How to handle issues:**
- *Cherry-pick conflict:* resolve markers, `git add`, then:
  ```bash
  git cherry-pick --continue
  ```
- *Picked the wrong commit:*
  ```bash
  git reset --hard HEAD~1     # if not yet pushed
  ```

---

## 15. git reset

**Definition:** Moves the current branch's pointer to a different commit — effectively rewriting which commit your branch currently points at. Three modes control what happens to the changes in between:
- `--soft` — keep changes staged
- `--mixed` (default) — keep changes, but unstaged
- `--hard` — discard changes completely

**Syntax:**
```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git reset --hard <commit-hash>
```

**Example:**
```bash
git reset --soft HEAD~1     # undo last commit, keep changes ready to re-commit differently
```

**When to use it:** Undoing LOCAL, unpushed commits — restructuring what you're about to commit. **Never use `reset` on commits that are already pushed/shared** — use `git revert` instead (§16).

**How to handle issues:**
- *Used `--hard` and lost work:*
  ```bash
  git reflog                       # find the commit hash before the reset
  git reset --hard <that-hash>     # recover it
  ```

---

## 16. git revert

**Definition:** Creates a brand-new commit that reverses the changes introduced by a specified previous commit — without altering or removing the original commit from history.

**Syntax:**
```bash
git revert <commit-hash>
git revert --no-commit <commit-hash>    # stage the revert without committing immediately (for combining multiple reverts)
```

**Example:**
```bash
git revert a1b2c3d
# creates a new commit: "Revert 'fix: update payment logic'"
```

**When to use it:** Undoing a commit that has ALREADY been pushed and possibly deployed/pulled by others — the safe alternative to `reset` for shared history, since it doesn't rewrite anything, just adds a corrective commit.

**How to handle issues:**
- *Revert itself causes a conflict:* resolve like any merge conflict, `git add`, then `git revert --continue`.
- *Need to revert a merge commit specifically:*
  ```bash
  git revert -m 1 <merge-commit-hash>    # -m 1 specifies which parent line to keep as the "mainline"
  ```

---

## 17. git restore

**Definition:** Restores files in the working directory or staging area back to a previous state — the modern, clearer-intent replacement for the file-restoring behavior that used to be overloaded onto `git checkout`.

**Syntax:**
```bash
git restore <file>                # discard unstaged changes
git restore --staged <file>       # unstage (keep the edits in working directory)
git restore --source=<commit> <file>   # restore a file to how it looked at a specific commit
```

**Example:**
```bash
git restore app.js                # discard uncommitted edits
git restore --staged app.js       # unstage, but keep the edits
```

**When to use it:** Discarding a mistake in your working directory, or un-staging a file you added by accident without losing your edits.

**How to handle issues:**
- *Accidentally discarded changes you actually wanted:* if unstaged and never committed, they're generally not recoverable — this is why `git diff` before `git restore` is a good habit.

---

## 18. git reflog

**Definition:** Shows a complete log of every place `HEAD` has pointed to — every commit, reset, checkout, rebase — even ones no longer reachable from any branch. This is Git's internal safety net; almost nothing is truly deleted until Git's garbage collector eventually runs (weeks by default).

**Syntax:**
```bash
git reflog
git reset --hard <hash-from-reflog>
```

**Example:**
```bash
git reflog
# a1b2c3d HEAD@{0}: reset: moving to HEAD~1
# d4e5f6g HEAD@{1}: commit: fix payment bug
```

**When to use it:** ANY time you think you've "lost" commits — after a bad `reset --hard`, an accidental branch deletion, or a messy rebase gone wrong.

**How to handle issues:** This command IS the fix for most "I lost my work" situations — find the commit hash from before the mistake, then `git reset --hard <hash>` or `git branch recovery-branch <hash>`.

---

## 19. git fetch

**Definition:** Downloads new commits, branches, and tags from a remote repository into your local `.git` database — but does NOT touch your working directory or current branch. Purely informational and safe.

**Syntax:**
```bash
git fetch origin
git fetch --all
```

**Example:**
```bash
git fetch origin
git log origin/main --oneline    # inspect what's new before merging it in
```

**When to use it:** Checking what's changed on the remote before deciding how to integrate it — safer than blindly pulling when you're unsure what's incoming.

**How to handle issues:** Fetch itself rarely causes issues since it never modifies your branch — if `git fetch` fails, it's almost always a network/auth issue (check `ssh -T git@github.com`).

---

## 20. git pull

**Definition:** Equivalent to `git fetch` followed immediately by merging (or rebasing, if configured) the fetched changes into your current branch.

**Syntax:**
```bash
git pull origin main
git pull --rebase
```

**Example:**
```bash
git pull --rebase origin main
```

**When to use it:** Regularly syncing your local branch with the remote's latest changes.

**How to handle issues:**
- *"Your local changes would be overwritten by merge":*
  ```bash
  git stash
  git pull
  git stash pop
  ```
- *Constant unwanted merge commits on every pull:*
  ```bash
  git config --global pull.rebase true    # make rebase the default pull behavior
  ```
- *"Refusing to merge unrelated histories":*
  ```bash
  git pull origin main --allow-unrelated-histories
  ```

---

## 21. git push

**Definition:** Uploads your local commits to update a branch on the remote repository.

**Syntax:**
```bash
git push
git push origin main
git push -u origin <branch>          # first push of a new branch, sets upstream tracking
git push --force-with-lease
```

**Example:**
```bash
git push -u origin feature/payment-flow
```

**When to use it:** Sharing your committed work with the remote/team, after committing locally.

**How to handle issues:**
- *"Failed to push some refs" / rejected:*
  ```bash
  git pull --rebase origin main
  git push
  ```
- *Need to push after a rebase (history changed):*
  ```bash
  git push --force-with-lease     # never plain --force on a shared branch
  ```
- *"No upstream branch":*
  ```bash
  git push -u origin <branch-name>
  ```

---

## 22. git remote

**Definition:** Manages the named connections ("remotes") between your local repo and repositories hosted elsewhere (like GitHub). `origin` is the conventional name for the primary remote.

**Syntax:**
```bash
git remote -v
git remote add origin <url>
git remote set-url origin <new-url>
git remote add upstream <url>     # common in fork workflows
```

**Example:**
```bash
git remote add upstream git@github.com:original-owner/repo.git
git fetch upstream
git merge upstream/main
```

**When to use it:** Setting up a repo's connection to GitHub, or adding a second remote when working with a forked repository.

**How to handle issues:**
- *Cloned via HTTPS but want to switch to SSH (avoid repeated password prompts):*
  ```bash
  git remote set-url origin git@github.com:user/repo.git
  ```

---

## 23. git tag

**Definition:** A permanent, non-moving pointer to a single specific commit — unlike a branch, a tag never advances. Used almost exclusively to mark release versions.

**Syntax:**
```bash
git tag v1.0.0
git tag -a v1.0.0 -m "Release 1.0.0"   # annotated — preferred, includes metadata
git push origin v1.0.0
git push origin --tags
git tag -d v1.0.0
```

**Example:**
```bash
git tag -a v2.1.0 -m "Release 2.1.0 — payment module"
git push origin v2.1.0
```

**When to use it:** Marking a specific commit as an official release point, so it can always be found and checked out exactly, regardless of how far `main` moves afterward.

**How to handle issues:**
- *Need to deploy/inspect an old release exactly:*
  ```bash
  git checkout v1.1.0    # detached HEAD, fine for read-only inspection or deployment
  ```
- *Tagged the wrong commit:*
  ```bash
  git tag -d v1.0.0
  git push origin --delete v1.0.0
  git tag -a v1.0.0 <correct-commit-hash> -m "Release 1.0.0"
  git push origin v1.0.0
  ```

---

## 24. git blame

**Definition:** Shows, line by line, which commit last modified each line of a file, along with the author and date.

**Syntax:**
```bash
git blame <file>
git blame -L 10,20 <file>     # only lines 10-20
```

**Example:**
```bash
git blame app.js
# a1b2c3d (Raj Akhare 2026-08-20) console.log("payment processed");
```

**When to use it:** Investigating who introduced a specific line/bug and why, during code review or debugging.

**How to handle issues:** If blame shows a large, unhelpful "reformatting" commit instead of the real author, use:
```bash
git blame -w --ignore-rev <reformat-commit-hash> <file>    # ignores whitespace-only changes and specific noisy commits
```

---

## 25. git bisect

**Definition:** A binary search tool across your commit history — you mark one commit "good" and one "bad," and Git automatically checks out midpoints for you to test, narrowing down the exact commit that introduced a bug in O(log n) steps.

**Syntax:**
```bash
git bisect start
git bisect bad                      # current commit is broken
git bisect good <commit-hash>       # a known working commit
# test the checked-out commit, then mark it:
git bisect good   # or
git bisect bad
# repeat until Git identifies the exact breaking commit
git bisect reset                    # return to your original branch when done
```

**Example:**
```bash
git bisect start
git bisect bad                # HEAD is currently broken
git bisect good v1.0.0        # this release was fine
# Git checks out a midpoint commit — test the app, then:
git bisect good                # if it works here
# Git narrows further, repeat until it reports the exact bad commit
git bisect reset
```

**When to use it:** A regression appeared somewhere in a long stretch of commits, and manually checking each one would take too long.

**How to handle issues:** If a commit in the range doesn't build/run at all, skip it instead of guessing:
```bash
git bisect skip
```

---

## 26. git rm

**Definition:** Removes a file from both the working directory AND stages that removal, in one step — as opposed to manually deleting a file, which only affects the working directory.

**Syntax:**
```bash
git rm <file>
git rm -r <folder>
git rm --cached <file>     # untrack the file but KEEP it on disk
```

**Example:**
```bash
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "chore: stop tracking .env"
```

**When to use it:** Removing a file from the project entirely, or specifically un-tracking a file that should never have been committed (secrets, build artifacts).

**How to handle issues:**
- *Accidentally committed a secret/API key:* removing it with `git rm --cached` only stops FUTURE tracking — the secret still exists in past commits. **Rotate/invalidate the actual credential immediately**; only then consider rewriting history with `git filter-repo` if full removal from history is required.

---

## 27. git mv

**Definition:** Renames or moves a file and stages that change in one step, equivalent to a manual rename/move followed by `git add` of both the old (deleted) and new (added) paths.

**Syntax:**
```bash
git mv old-name.js new-name.js
```

**Example:**
```bash
git mv utils.js helpers.js
git commit -m "refactor: rename utils.js to helpers.js"
```

**When to use it:** Renaming files while keeping Git's rename-tracking clean (helps `git log --follow` and `git blame` continue working across the rename).

**How to handle issues:** If you manually renamed a file (via file explorer) instead of using `git mv`, `git status` will show it as one deleted + one new untracked file — Git usually still detects it as a rename automatically once staged, but `git mv` guarantees this cleanly.

---

## 28. .gitignore

**Definition:** A plain-text file listing file/folder patterns that Git should never track. It only prevents NEW files matching those patterns from being staged — it has no effect on files already tracked.

**Syntax (file content, not a command):**
```gitignore
node_modules/
.env
dist/
build/
*.log
.DS_Store
```

**When to use it:** Excluding dependency folders, secrets, build output, and OS-generated junk files from version control, right from the start of a project.

**How to handle issues:**
- *Added a pattern but the file still shows in `git status`:* it was already tracked before — ignoring alone won't remove it.
  ```bash
  git rm -r --cached folder-or-file
  git commit -m "chore: stop tracking previously committed file"
  ```
- *Need a global ignore file across ALL your repos (e.g. editor config files):*
  ```bash
  git config --global core.excludesfile ~/.gitignore_global
  ```

---

## 29. Merge Conflict Markers — how to read and fix them

**Definition:** When Git cannot automatically combine changes (because both sides modified the exact same lines), it inserts conflict markers directly into the file and pauses the operation (merge/rebase/cherry-pick/stash-pop) for you to resolve manually.

**What it looks like:**
```
<<<<<<< HEAD
console.log("version from your current branch");
=======
console.log("version from the incoming branch");
>>>>>>> feature/payment-flow
```
- Between `<<<<<<< HEAD` and `=======` → your current branch's version
- Between `=======` and `>>>>>>> branch-name` → the incoming branch's version

**How to fix it, step by step:**
```bash
git status                       # 1. see every file still in conflict

# 2. open each file, decide: keep yours, keep theirs, or manually combine both
# 3. DELETE the markers themselves (<<<<<<<, =======, >>>>>>>) — very common mistake to forget this

git add resolved-file.txt        # 4. stage the resolved file

git commit                       # 5a. if this was a `git merge` (message pre-filled)
git rebase --continue            # 5b. if this was a `git rebase`
git cherry-pick --continue       # 5c. if this was a `git cherry-pick`
```

**Escape hatches if you want to cancel entirely:**
```bash
git merge --abort
git rebase --abort
git cherry-pick --abort
```

**Force-taking one entire side without manual editing:**
```bash
git checkout --ours file.txt      # take YOUR version entirely
git checkout --theirs file.txt    # take THEIR version entirely
git add file.txt
```

**When conflicts commonly happen:** two people editing the same function/lines, a long-lived branch that diverged too far from `main`, or reordering/rebasing commits that touch overlapping code.

**Habit that reduces conflicts:** pull/rebase from `main` frequently, keep branches short-lived, keep PRs small and focused.

---

*Keep this file updated as you encounter new commands or new real-world issues — a living reference is far more valuable than a one-time read.*
