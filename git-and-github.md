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

# Module 7: Merge Conflicts

## What is a merge conflict?
A merge conflict occurs when Git cannot automatically reconcile changes made in different development histories.

Imagine two developers working on the same project:
- Developer A modifies a particular section of a file on feature-login.
- Developer B modifies that same section differently on main.
- Git attempts to combine their work.
If Git cannot determine how to combine the changes safely, it reports a merge conflict.

**Important:** A merge conflict does not mean your repository is corrupted. It simply means Git needs human guidance to decide how the changes should be combined.

## Common causes of merge conflicts
There are several situations that can produce conflicts.
### A. Same-line modifications
Two developers modify the same line differently.

For example:
- Developer A changes a configuration value to production.
- Developer B changes that same value to testing.
Git cannot automatically determine which value should be retained.

### Overlapping changes
Developers modify different lines, but their changes overlap in a way Git cannot safely reconcile.

### File deletion and modification
One developer deletes a file while another modifies that same file.

Git cannot automatically assume whether the file should remain deleted or be restored with the modifications.

### Rename conflicts
Two developers independently rename the same file differently, or one renames a file while another modifies or renames it in a conflicting way.

## Types of merge conflicts
Conflict type	|  Explanation
Content conflict	|  Incompatible changes to file contents
Modify/delete conflict	|  One branch modifies a file while another deletes it
Rename conflict	|  Conflicting file renames
Add/add conflict	|  Both branches independently add files at the same path
File/directory conflict	|  One branch creates a file where another creates a directory, or vice versa

These distinctions are useful when interpreting Git conflict reports.

## Understanding conflict markers
When Git encounters a content conflict, it can mark the conflicting section in the affected file.

The markers help identify the competing changes.

Conceptually:
```python
<<<<<<< HEAD
Change from the current branch
=======
Change from the incoming branch
>>>>>>> feature-branch
```
What each marker means:
Marker	|  Meaning
<<<<<<< HEAD	|  Beginning of the current branch's conflicting section
=======	|  Separates the two competing versions
>>>>>>> feature-branch	|  End of the incoming branch's conflicting section

These markers are temporary indicators of unresolved content. They are not part of the intended final application code.

**Assessment trap:** ======= is the separator between competing changes, not a marker indicating that the merge has succeeded.

## How Git conflict resolution works
The general resolution process involves:
1. Identifying the conflicting files.
2. Examining the competing changes.
3. Understanding the intended final result.
4. Choosing one version, combining both, or creating a different appropriate result.
5. Marking the conflict as resolved.
6. Completing the merge or integration operation.
An important distinction:

Resolving a conflict is not necessarily choosing one developer's work over another's. Sometimes both changes are valid and should be combined.

## Who resolves merge conflicts?
Git does not make business or design decisions about which change is correct.

The developer or team must determine the appropriate final result.

For example, suppose:
- One developer changes a product's tax calculation.
- Another changes its discount calculation.
Even if both changes appear technically compatible, the team must verify that their combined behavior is correct.

This is why code review and communication are important in collaborative development.

## Merge conflicts vs merge failures
These concepts are related but not identical.
Merge conflict	|  Merge failure
Git cannot automatically reconcile particular changes	|  A merge operation cannot complete
Often requires human resolution	|  May have different causes
Can occur even when both branches are valid	|  Could result from conflicts or other problems

For example, a merge may fail because of unresolved conflicts, but not every failed merge is necessarily caused by a content conflict.

## Preventing unnecessary conflicts
Although conflicts are sometimes unavoidable, development teams can reduce their frequency.

Useful practices include:
- Communicating before modifying shared files.
- Keeping branches reasonably short-lived.
- Frequently integrating changes from the main development branch.
- Dividing work clearly among team members.
- Reviewing changes before merging.
- Avoiding unnecessary modifications to shared files.
**Important:** Frequent integration can reduce the likelihood of large, complicated conflicts, but it cannot guarantee conflict-free merges.

## Important assessment distinctions
Question	Correct understanding
Does a conflict mean Git is broken?	No
Does Git always choose the correct change?	No
Can both developers' changes be retained?	Yes
Does deleting a file while another branch modifies it cause a conflict?	It can
Are conflict markers permanent Git syntax?	No
Does resolving a conflict automatically mean the merge is complete?	Not necessarily
Can conflicts happen during rebasing?	Yes

# Module 8: Git Commands and Their Functions
## Repository initialization and inspection
These commands help establish and inspect a Git repository.
Command	|  Purpose
git init	|  Initializes a new local Git repository
git status	|  Displays the current state of the working directory and staging area
git log	|  Displays commit history
git show	|  Displays details about a particular Git object, commonly a commit
git diff	|  Shows differences between versions of files

### Important distinctions
git init vs git clone
- git init creates a new local Git repository.
- git clone creates a local copy of an existing repository, including its history.
git status vs git log
- git status tells you about the current state of your files and staging area.
- git log tells you about the recorded commit history.
git diff vs git show
- git diff compares changes between specified states.
- git show presents information about a particular Git object, commonly a commit and its changes.

##Commands for staging and committing
These commands control how changes become part of Git history.
Command	| Purpose
git add	| Adds changes to the staging area
git commit	| Records staged changes as a commit
git commit --amend	| Replaces the latest commit with an amended version

### Understanding the staging process
Remember the three main Git areas:
1. Working directory.
2. Staging area.
3. Git repository.

### Branch management commands
These commands help developers manage separate development lines.
Command	Purpose
git branch	Lists, creates or deletes local branches, depending on its options
git switch	Switches between branches
git checkout	Older, multifunctional command for switching branches and checking out commits or files
git merge	Integrates another branch into the current branch
git rebase	Replays commits onto a new base

**git switch vs git checkout 
This is an important distinction.

Historically, git checkout performed several different operations:
- Switching branches.
- Checking out particular commits.
- Restoring files from another state.
Modern Git introduced more focused commands:
- git switch for switching branches.
- git restore for restoring files.
This separation makes the commands easier to understand.

**Assessment trap:** git switch is primarily for changing branches, while git checkout has broader historical functionality.

## Remote repository commands
These commands are essential when working with GitHub, GitLab or other remote hosting platforms.
Command	Purpose
git remote	Manages remote repository references
git fetch	Downloads remote updates without integrating them into the current branch
git pull	Fetches remote updates and integrates them into the current branch
git push	Uploads local commits to a remote repository
git clone	Creates a local copy of an existing repository

### The difference between fetch, pull and push
- Fetch = retrieve remote updates
- Pull = retrieve and integrate remote updates.
- Push = send local commits to the remote.

## Undoing and recovering changes
This section is particularly important because several Git commands appear to perform similar operations.

The major commands are:
- git reset
- git revert
- git restore
- git stash
- git reflog

### git reset 
git reset moves the current branch reference to another commit and, depending on the selected mode, may also affect the staging area and working directory.

It has three major modes:
Mode	| Branch pointer	| Staging area	| Working directory
--soft	| Moves	| Preserved	| Preserved
--mixed	| Moves	| Reset to target	| Preserved
--hard	| Moves	| Reset to target	| Reset to target

The default mode is --mixed.

Understanding the modes:
- Soft reset: Moves the branch pointer but keeps the changes staged.
- Mixed reset: Moves the branch pointer and unstages changes, but keeps them in the working directory.
- Hard reset: Moves the branch pointer and resets both the staging area and working directory to the target commit.

**caution:** A hard reset can discard uncommitted changes. It should not be treated as a harmless undo operation.

### Git revert
git revert creates a new commit that reverses the changes introduced by an earlier commit.

Unlike reset, it does not normally remove the earlier commit from history.

#### Reset vs Revert
Reset	| Revert
Moves a branch pointer	| Creates a new commit
Can rewrite branch history	| Preserves existing history
Can affect staged and working files	| Normally changes files through a new commit
Often used for local history adjustments	| Often used to safely undo shared changes

**MCQ trap:** git revert does not erase the original commit.

### Git restore
git restore restores files in the working directory or staging area, depending on the options used.

It is primarily concerned with file contents, rather than moving the current branch pointer.

### Git stash
git stash temporarily stores uncommitted changes so that you can return to a cleaner working directory.

Common uses include:
- Temporarily switching to another branch.
- Pausing unfinished work.
- Handling an urgent task without committing incomplete changes.
A stash is not the same as a normal commit on your branch.

### Git reflog
git reflog records movements of references such as HEAD and branch pointers in the local repository.

It can help recover commits or locate previous states after operations such as resets or rebases.

Important: Reflog is a local recovery mechanism, not a permanent shared remote history.

### Other useful Git commands
Command	Purpose
git tag	Creates, lists or manages tags
git cherry-pick	Applies the changes introduced by selected commits onto the current branch
git bisect	Helps identify the commit that introduced a bug using a binary-search process
git clean	Removes untracked files from the working directory
git rm	Removes tracked files from the working tree and stages the removal
git mv	Moves or renames files while staging the change
git archive	Creates an archive of selected repository content
git grep	Searches tracked files for text patterns

### Common command confusion — examination table
Similar commands	Key difference
init vs clone	Create a new repository vs copy an existing one
status vs log	Current file state vs commit history
add vs commit	Stage changes vs record a commit
fetch vs pull	Retrieve updates vs retrieve and integrate
push vs pull	Upload commits vs retrieve and integrate
reset vs revert	Move branch pointer vs create a reversing commit
switch vs checkout	Focused branch switching vs broader historical command
restore vs reset	Restore file contents vs move branch reference and potentially alter other states
stash vs commit	Temporarily store unfinished changes vs record a normal commit
