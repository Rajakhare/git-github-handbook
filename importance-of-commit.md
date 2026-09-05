## 🧠 What I Should Remember

### Commit

A **commit is a snapshot of the project at a particular point in time**, not just a record of the lines that changed.

A commit contains:

* A unique identifier (hash)
* A reference to its parent commit
* Author/committer information
* Timestamp
* Commit message
* A reference to the project's tree (the files and directories in that snapshot)

The important relationship is:

```text
Project state
     ↓
  Snapshot
     ↓
   Commit
     ↓
  Parent commit
     ↓
   History
```

So Git history is essentially a chain of commits:

```text
A ─── B ─── C ─── D
```

Each commit points backward to the commit before it.

A **branch is a movable name/label pointing to a commit**:

```text
A ─── B ─── C ─── D
                  ↑
                main
```

When a new commit is created, the branch moves forward:

```text
A ─── B ─── C ─── D ─── E
                      ↑
                    main
```

> **Core mental model:**
> **Commits represent snapshots → commits point to parents → branches point to commits.**

This mental model is the foundation for understanding **branching, merging, rebasing, and Git history**.

---

### Git Setup

Before using Git regularly, configure your identity and preferred settings:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

These details are associated with the commits you create.

SSH can be configured so your machine can authenticate with GitHub using an SSH key instead of repeatedly entering credentials.

---

### Starting a Repository

There are two common ways to get a Git repository:

```bash
git init
```

Creates a new Git repository in the current project.

```bash
git clone <url>
```

Downloads an existing repository along with its history and automatically configures the remote, usually named `origin`.

The important concept:

```text
git init
     ↓
creates .git
     ↓
Git starts tracking the project
```

The `.git` directory contains Git's repository data and history.

If `.git` is deleted, the project files remain, but Git no longer has the repository's history or tracking information.

---

### The Daily Git Loop

The normal workflow is:

```text
1. Check the current state
        ↓
   git status

2. See what changed
        ↓
   git diff

3. Choose changes to include
        ↓
   git add

4. Create a snapshot
        ↓
   git commit

5. Send commits to remote repository
        ↓
   git push
```

Think of it as:

```text
Working Directory
       ↓
     git add
       ↓
Staging Area
       ↓
   git commit
       ↓
Local Repository
       ↓
    git push
       ↓
Remote Repository
```

### Important distinction

```bash
git add .
```

does **not** create a commit.

It only moves selected changes into the **staging area**.

```bash
git commit -m "message"
```

creates the actual **commit/snapshot** in the local repository.

```bash
git push
```

sends your local commits to the configured remote repository.

Also remember:

```bash
git commit -am "message"
```

only automatically stages **modified and deleted tracked files**.

It does **not** include new/untracked files.

---

### Commit Messages

A commit message should help your future self and teammates understand the purpose of the commit.

A good commit message explains **what the commit represents**, while the diff shows the exact code changes.

A common convention is:

```text
type(scope): short summary
```

Examples:

```text
feat(auth): add OTP verification
fix(login): handle expired token
refactor(user): simplify validation
docs(git): add commit explanation
test(auth): add signup tests
```

> **Remember:** The goal of a commit is not simply to save code. It creates a meaningful, identifiable point in the project's history.
