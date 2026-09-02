# 1. What Git Actually Is

## 1.1 Git = Version Control System

**Git** is a **Version Control System (VCS)**.

### What is Version Control?

Version control means **tracking and managing different versions of a project over time**.

For example, imagine a project changes like this:

```text
Version 1 → Version 2 → Version 3 → Version 4
```

Each version represents the state of the project at a particular point in time.

### What does Git help us do?

Git allows us to:

* Track changes in a project
* See what changed
* Know when a change happened
* Know who made the change
* Go back to an earlier version
* Work on different ideas without affecting the main work
* Combine changes made by multiple developers

### Simple definition

> **Git is a tool that records the history of changes in a project and allows us to manage different versions of that project.**

---

# 1.2 Why Do We Need Git?

Before Git, developers could manually create copies of their projects:

```text
project_final.zip
project_final_v2.zip
project_final_v2_ACTUAL_FINAL.zip
project_final_v2_ACTUAL_FINAL_fixed.zip
```

This approach creates problems.

### Problem 1: Difficult to identify the correct version

When there are many copies:

```text
final.zip
final_v2.zip
final_v3.zip
final_fixed.zip
final_latest.zip
```

It becomes difficult to know which version is actually the latest or correct one.

### Problem 2: Difficult to know what changed

Suppose we have:

```text
Version 1
Version 2
```

Looking at both folders does not easily tell us:

* Which files changed?
* Which lines changed?
* Who changed them?
* When were they changed?
* Why were they changed?

Git keeps this information as part of the project's history.

### Problem 3: Difficult to undo changes

Suppose the project was working correctly:

```text
Working Project
      ↓
Made large changes
      ↓
Something broke
```

Without version control, we may have to manually undo our changes.

With Git, we can use the project's previous history to return to an earlier state.

---

# 1.3 Git's Main Purpose

The core idea of Git is:

> **Git remembers the history of your project.**

Think of Git as a **timeline for your project**.

For example:

```text
Initial Project
      ↓
Added Login
      ↓
Added Signup
      ↓
Added Payment
      ↓
Fixed Payment Bug
```

Each point represents a state of the project that Git can remember.

---

# 1.4 Git Stores Snapshots

A very important concept:

> **Git does not simply store a collection of file copies. It records snapshots of the project's state.**

A **snapshot** means:

> The state of the project at a particular moment.

Suppose our project contains:

```text
project/
├── index.html
├── style.css
└── app.js
```

At one point, Git records a snapshot:

```text
Snapshot 1

index.html → current state
style.css  → current state
app.js     → current state
```

Later, we modify `app.js` and save another snapshot:

```text
Snapshot 2

index.html → same state
style.css  → same state
app.js     → changed state
```

Later, we modify `style.css`:

```text
Snapshot 3

index.html → same state
style.css  → changed state
app.js     → previous changed state
```

Therefore, Git can keep track of how the project evolved over time.

---

# 1.5 What is a Commit?

A **commit** is a saved point in Git's project history.

For example:

```bash
git commit -m "Add login page"
```

This tells Git:

> Save the current state of my work as a point in the project's history.

Think of a commit as a **checkpoint** in a game.

```text
Checkpoint 1
     ↓
Checkpoint 2
     ↓
Checkpoint 3
     ↓
Checkpoint 4
```

In Git:

```text
Commit 1
   ↓
Commit 2
   ↓
Commit 3
   ↓
Commit 4
```

So:

> **Commit = a recorded checkpoint/snapshot in the project's history.**

---

# 1.6 Commits Form a History

Git connects commits together.

For example:

```text
Commit A → Commit B → Commit C → Commit D
```

Where:

```text
A = Initial project
B = Added login
C = Added signup
D = Fixed authentication bug
```

Each commit has a relationship with the commit that came before it.

Conceptually:

```text
D
↓
C
↓
B
↓
A
```

Because Git maintains these relationships, it can reconstruct the project's history.

---

# 1.7 Project History = Timeline

If we connect enough commits together, we get the project's history:

```text
A → B → C → D → E
```

This can be thought of as a **timeline of the project**.

We can inspect what the project looked like at different points in this timeline.

For example:

```text
A → B → C → D
        ↑
   previous state
```

This is why Git makes it possible to look back at previous work.

---

# 1.8 Branching

Git can also create a separate line of development called a **branch**.

Suppose the main project is:

```text
A → B → C
```

Now we want to experiment with a new feature.

We can create another line:

```text
             D → E → F
            /
A → B → C
```

The original line can continue separately while the new feature is developed on another branch.

### Why is this useful?

It allows developers to:

* Experiment safely
* Develop features separately
* Avoid disturbing the main project
* Work on multiple features at the same time

---

# 1.9 Working With Multiple Developers

Git is also designed for collaboration.

Suppose two developers are working on the same project.

Developer A:

```text
Works on Login
```

Developer B:

```text
Works on Dashboard
```

They can work separately and later combine their changes.

Conceptually:

```text
              Login changes
             /
Project ────
             \
              Dashboard changes
```

Combining different lines of development is called **merging**.

---

# 1.10 Git vs GitHub

**Git and GitHub are different things.**

### Git

Git is the **version control software**.

It runs on your computer and manages your project's history.

Examples:

```bash
git init
git add
git commit
git log
```

### GitHub

GitHub is an **online platform for hosting and collaborating on Git repositories**.

Simplified:

```text
Your Computer
     │
     │ Git
     ↓
Local Git Repository
     │
     │ Internet
     ↓
GitHub
```

Important:

> **Git does not require GitHub.**

You can use Git completely on your own computer without GitHub.

---

# 1.11 Complete Mental Model

Think about Git like this:

```text
                 PROJECT
                    │
                    │
              Make changes
                    │
                    ↓
                  Git
                    │
                    ↓
                 Commit
                    │
                    ↓
              Saved checkpoint
                    │
                    ↓
                History
                    │
          ┌─────────┼─────────┐
          ↓         ↓         ↓
       Inspect    Go back   Branch
                              │
                              ↓
                           Experiment
```

The basic flow is:

```text
Change project
      ↓
Create commit
      ↓
Git records that point
      ↓
Make more changes
      ↓
Create another commit
      ↓
History grows
```

---

# 1.12 Important Terms

| Term                | Meaning                                                       |
| ------------------- | ------------------------------------------------------------- |
| **Git**             | Version control software                                      |
| **Version**         | A particular state of a project                               |
| **Version Control** | Managing and tracking project changes over time               |
| **VCS**             | Version Control System                                        |
| **Snapshot**        | State of the project at a particular point in time            |
| **Commit**          | A recorded checkpoint in Git history                          |
| **History**         | The sequence of recorded commits                              |
| **Branch**          | A separate line of development                                |
| **Merge**           | Combining changes from different lines of development         |
| **GitHub**          | Online platform for hosting/collaborating on Git repositories |

---

## ⭐ Core Understanding

The most important chain to remember is:

```text
Project
   ↓
Changes
   ↓
Snapshot
   ↓
Commit
   ↓
Commit + Commit + Commit
   ↓
Project History
```

And Git uses this history to allow us to:

```text
Track changes
     +
Understand history
     +
Go back to previous states
     +
Create branches
     +
Collaborate with others
```

### One-line definition

> **Git is a version control system that records snapshots of a project's state as commits and connects those commits into a history, allowing developers to track, manage, and collaborate on changes.**
