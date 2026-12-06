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

# Module 6: Branching and merging
## What is branching?
Branching is the process of creating separate development lines within a Git repository.

Imagine you're developing an application. You have a stable version on main, but you want to introduce three new features:
- User authentication.
- A payment system.
- A search feature.
You can create separate branches for each feature.
Each developer can work on a separate branch without immediately changing the main development line.
**Why is branching important?**
1. Isolation: Changes can be developed separately.
2. Parallel development: Multiple developers can work simultaneously.
3. Experimentation: Developers can test ideas without directly affecting the main branch.
4. Stability: The main branch can remain stable while new features are developed.
5. Collaboration: Teams can review changes before integrating them.

**Important:** Branching does not automatically create a backup or protect against every mistake. It provides separation between development histories.

## What is merging?
Merging is the process of combining changes from different branches into a shared development history.

For example:
- Developer A works on feature-login.
- Developer B works on feature-search.
- Both features are eventually integrated into main.
Git provides different strategies for accomplishing this.

The two fundamental merge strategies you should understand are:
1. Fast-forward merge.
2. Three-way merge.

## Fast-forward merge
A fast-forward merge happens when the branch being merged can be incorporated simply by moving the target branch pointer forward.

This is possible when the target branch has not developed additional commits since the feature branch split from it.

### Key characteristics
- The target branch has no new independent commits to reconcile.
- Git moves its pointer forward.
- No merge commit is necessary.
- The existing commit history remains linear.
**Assessment point:** A fast-forward merge does not create a new commit.

## Three-way merge
A three-way merge happens when both branches have developed independently after they separated.

Git examines three important points:
1. The common ancestor (merge base).
2. The latest commit on the target branch.
3. The latest commit on the branch being merged.
The common ancestor is the most recent shared commit in their history.

### Key characteristics
- Both branches have independent changes.
- Git uses the common ancestor to determine what changed.
- Git combines the changes where possible.
- A merge commit is normally created.
- The merge commit typically has two parents.
**Assessment point:** A normal three-way merge creates a merge commit with two parent commits.

## Understanding the merge base
The merge base is the best common ancestor Git identifies between two branches.

Why does it matter?

Git needs to understand what the branches shared before they developed independently. This helps it distinguish existing content from new changes.

Without considering their common history, combining branches would be much more difficult.

Remember:
- Merge base = common historical starting point.
- Merge commit = new commit that joins development histories.
They are not the same thing.

## Git merge vs Git rebase
This is an especially important MCQ topic.

Both merge and rebase integrate changes from different development lines, but they do so differently.
Git merge	| Git rebase
Combines branch histories	| Replays commits onto a new base
Preserves existing commit identities	| Creates new commit identities for replayed commits
Can create a merge commit	| Usually creates a more linear history
Preserves the original branching structure	| Rewrites the affected branch's history

### Important rebase concept
Rebase does not simply move existing commits.

It replays changes and creates new commits with different identities.

This matters because commit identity depends on its content and metadata, including its parent reference.

**Important caution:** Rewriting commits that other developers already depend on can cause collaboration problems. Rebasing shared public history should be handled carefully.

## Other merging concepts
### Merge commit
A merge commit is a commit that joins two or more lines of development.

It commonly has two parents in a normal two-branch merge.

### Squash merge
A squash merge combines the changes from a branch into one consolidated commit on the target branch.

It keeps the target branch's history simpler, but does not preserve the feature branch's individual commits as separate commits on that branch's history.

### Conflict during merging
Sometimes Git cannot automatically combine changes because the branches contain incompatible modifications.

This is called a merge conflict.

We will study this in detail in Module 7.

## Key assessment distinctions
Term	|  What to remember
Branching	|  Separate lines of development
Merging	|  Combining development histories
Fast-forward	|  Moves a branch pointer forward
Three-way merge	|  Uses a common ancestor and both branch tips
Merge base	|  Common ancestor
Merge commit	|  Joins development histories
Rebase	Replays |  commits onto another base
Squash merge	|  Combines changes into one commit
Merge conflict	|  Git cannot automatically reconcile some changes