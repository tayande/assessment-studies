# Module 5: Git Commits, Branches and HEAD
In this module, we'll understand how Git records project history, how branches work internally, and how HEAD identifies your current position in that history.

## Understanding a Git commit
A commit is a recorded snapshot of your project's state at a particular point in time. Think of it as a checkpoint in your project's history.
Every commit contains important information:
- Snapshot: The state of the tracked files at that point.
- Commit ID (hash): A unique identifier for the commit.
- Author: The person who originally created the change.
- Committer: The person who created the commit object.
- Timestamp: When the commit was created.
- Commit message: A description of the change.
- Parent reference: Links the commit to its previous commit or commits.

For example, imagine a project with this history:
`Project history
1. Commit A — Initial project
   
   Created the initial project structure.
2. Commit B — Added homepage
   
   Introduced the homepage.
3. Commit C — Added login feature
   
   Introduced login functionality.`
Each commit points back to its parent commit, allowing Git to reconstruct the project's history.
**Important:** Git uses a snapshot-based model. It records the state of the project, reusing existing file objects where possible. It does not simply save a complete duplicate of every file at every commit.

## Understanding branches
A branch is a movable pointer to a commit.

It allows developers to work on different features or changes without immediately affecting the main development line.

### Important branch characteristics
1. Creating a branch does not duplicate the entire project.
2. A branch is essentially a lightweight reference to a commit.
3. Different branches can contain different development histories.
4. New commits normally move the current branch pointer forward.
5. Branches make parallel development possible.

**Assessment trap:** A Git branch is not a separate physical copy of your entire repository. It is a reference pointing to a commit.

## Understanding HEAD
HEAD is a special reference that identifies your current position in Git's history.

In normal circumstances, HEAD points to the branch you currently have checked out.
When you switch to another branch, HEAD follows that branch.
For example, switching from main to feature-login changes the branch that HEAD identifies.

### What is a detached HEAD?
A detached HEAD occurs when HEAD points directly to a commit rather than to a branch name.

This commonly happens when checking out a specific commit instead of a branch.

You can inspect old commits without being on a branch. However, if you create new commits in this state, they won't automatically belong to a named branch. If you later leave them without creating a branch to preserve them, they may eventually become eligible for garbage collection.

**Assessment trap:** Detached HEAD does not mean Git is broken. It is a valid Git state.

## Branch vs Commit vs HEAD vs Tag
These four concepts are related but serve different purposes.
Concept	| Meaning
Commit	| Records a project snapshot and its history references
Branch	| Movable pointer to a commit
HEAD	| Identifies the current checkout position
Tag	| Names a particular Git object, commonly a commit

Understanding tags
A tag is a reference used to mark a specific point in history.

Tags are commonly used to identify software releases.

For example:
- v1.0.0 — First stable release.
- v1.1.0 — New release with additional features.
- v2.0.0 — Major release.
There are two major tag types:
- Lightweight tag: A simple reference to an object.
- Annotated tag: A separate Git object containing additional information, such as the tagger, date and message.
Annotated tags are commonly preferred for official releases.

## Understanding Git history as a DAG
Git history is represented as a Directed Acyclic Graph (DAG).

Let's break that down:
- Directed: Connections have a specific direction, from a commit to its parent.
- Acyclic: Following parent references cannot create a cycle.
- Graph: Commits are connected through relationships.
This structure allows Git to support branching and merging.

A merge commit can have two or more parents, which is why Git history is not always a simple straight line.

## Common MCQ traps
Statement	| Correct understanding
A branch is a complete copy of a repository.	| False
A commit has a unique identifier.	| True
HEAD always points directly to a branch.	| False
Detached HEAD is an error.	| False
Tags are commonly used for releases.	| True
Git history must be linear.	| False
A branch normally advances when a commit is made on it.	| True

