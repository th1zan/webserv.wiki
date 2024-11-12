# Concepts

## Git vs. GitHub

- **Git** is a local version control system for projects that records snapshots (*commits*) and allows you to navigate between them or merge them.
    - The commands `git add` and `git commit` are used to stage files for a snapshot and create a snapshot, respectively.

- **GitHub** is an external service that enables remote storage, sharing, and collaboration on Git repositories.
    - The commands `git pull` and `git push` are associated with GitHub and allow you to receive and send updates to your local Git repository.
## Commit

A commit is a snapshot of all the files in a project.

- The snapshot only includes files that have been "staged," meaning they were added to the commit using the `git add` command. Modified files that are saved but not staged will not be included in the commit.
- Each commit has a unique reference, such as `42cc1f7..532d33e`.
 
## Staging Area

The staging area is where you add copies of files in preparation for a commit. The commit will include all the files that you have placed in the staging area. It will not include files you haven't staged, even if those files have been modified.

## HEAD

HEAD is a reference to a commit. It indicates which branch or commit you are currently viewing in your project directory. You can navigate to other commits or branches by moving HEAD.

If you move HEAD to point to a commit instead of a branch, it is said to be in a "detached" state.

Equivalent commands: `git switch main` or `git checkout main`.

## Working Tree

The working tree consists of the files in your current Git directory. It includes the files as they appear in the commit pointed to by HEAD, along with any uncommitted changes you may have made. If you switch HEAD to another commit, the files in your working tree will be updated to reflect that change.

## Branch
In Git, a branch is a reference to a specific commit, similar to a Post-it note attached to that commit. A commit is essentially a snapshot of the repository at a given time.

A branch acts like a name tag affixed to a particular commit, and you can move this name tag using various Git operations.

The default branch is called "main." Previously, the default branch was named "master," and it remains so in some older repositories.

To create a new branch, follow these steps:

1. Switch to the commit or branch from which you want to create the new branch.
2. Create the new branch there and switch HEAD to point to the new branch using `git switch -c newbranch`.

Typically, you can switch to another branch (i.e., have HEAD point to that branch) with `git switch branchname`. However, if the branch doesn’t exist, use the `-c` option to create the branch before switching to it.

Important note: The branches created here exist only on your local clone; they are not automatically propagated back to the original repository from which you cloned.

## Github repo

Git (locally) contains clones of a GitHub repository (remote). These are complete, standalone copies of the entire commit history of a remote repository. 

After you clone a repository, there are two copies: one remote and one local to your computer. These clones are entirely separate, and changes made to your local repository will not affect the remote clone unless you explicitly synchronize them. 

Once you have a clone, there are two main operations you typically use:
	  - **Push**: This uploads your local commits to the remote repository.
	  - **Pull**: This downloads the remote commits to your local repository. A pull actually performs two actions: (a) fetching all changes from the remote repository and (b) merging those changes.

## Origin
Origin is an alias for the remote repository from which you initially cloned. Therefore, origin/main refers to the "main" branch on the repository you originally cloned.

## Merge
Merging is the process of synchronizing two branches. The branch you are on is the one into which you are incorporating changes. For example, if you are on Branch A and instruct Git to merge Branch B, the changes from Branch B will be applied to Branch A.

Once you've finished merging a branch, you can easily delete it. **This action does not delete any commits**; it merely removes the branch "label," making it unavailable for further use. All commits remain accessible.

Merging is done locally, and then you push the changes.

It's crucial to note that if a conflict occurs during merging, you remain in a "merge" state, with Git awaiting additional merge-specific commands. You can resolve the conflict and commit the changes to complete the merge, or you can cancel the merge as if it never started.

1. Edit the conflicting file(s), remove any extraneous lines, and correct the file(s).
2. Use `git add` to stage the file(s).
3. Use `git commit` to finalize the merge.

### Before merging

```mermaid
graph TD;
    A(Main Branch - Commit 1) --> B(Main Branch - Commit 2);
    B --> C(Main Branch - Commit 3);
    B --> D(Feature Branch - Commit A);
    D --> E(Feature Branch - Commit B);
    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#f9f,stroke:#333,stroke-width:2px;
    style C fill:#f9f,stroke:#333,stroke-width:2px;
    style D fill:#bbf,stroke:#333,stroke-width:2px;
    style E fill:#bbf,stroke:#333,stroke-width:2px;
```

### After merging

```mermaid
graph TD;
    A1(Main Branch - Commit 1) --> B1(Main Branch - Commit 2);
    B1 --> C1(Main Branch - Commit 3);
    C1 --> F(Merge Commit);
    B1 --> D1(Feature Branch - Commit A);
    D1 --> E1(Feature Branch - Commit B);
    E1 --> F;
    style A1 fill:#f9f,stroke:#333,stroke-width:2px;
    style B1 fill:#f9f,stroke:#333,stroke-width:2px;
    style C1 fill:#f9f,stroke:#333,stroke-width:2px;
    style D1 fill:#bbf,stroke:#333,stroke-width:2px;
    style E1 fill:#bbf,stroke:#333,stroke-width:2px;
    style F fill:#8f8,stroke:#333,stroke-width:2px;
```

## Rebase

Rebasing integrates changes from one branch into another by moving or combining a sequence of commits. It changes the base of your current branch and reapplies your changes on top of the new base. Unlike merging, which combines changes and retains both branches' histories, rebasing creates a linear history by placing your commits after the target branch's commits. This makes the history cleaner but rewrites commit history.

Example: Rebasing during a pull. If the local branch and the remote branch have diverged, meaning there are commits on both branches since the last synchronization, Git will fetch the data from the remote repository to the local repository. Then, it will reapply your local commits on top of the fetched data.

After completing a rebase, it's important to note that the commit history of your branch has been rewritten. This means the original branch can be safely deleted, as it no longer serves a purpose. The commits themselves remain in the history, but they may have new commit hashes due to the rebase process.

Rebasing is usually done locally, and you should push the updated branch afterward to ensure the remote repository reflects these changes.

It's crucial to be aware that conflicts can occur during a rebase, similar to merging. In such cases, Git will stop and allow you to resolve the conflicts before continuing. You can either resolve the conflicts and continue the rebase process or abort the rebase to return to the original branch state.

To resolve conflicts during rebasing, follow these steps:

1. Edit the conflicting file(s), resolve any discrepancies, and ensure the file(s) are correct.
2. Use `git add` to stage the resolved file(s).
3. Use `git rebase --continue` to proceed with the rebase, or use `git rebase --abort` to cancel it.

### Before rebasing

```mermaid
graph TD;
    A(Main Branch - Commit 1) --> B(Main Branch - Commit 2);
    B --> C(Main Branch - Commit 3);
    C --> D(Main Branch - Commit 4);
    B --> E(Feature Branch - Commit A);
    E --> F(Feature Branch - Commit B);
    F --> G(Feature Branch - Commit C);
    style A fill:#f9f,stroke:#333,stroke-width:2px;
    style B fill:#f9f,stroke:#333,stroke-width:2px;
    style C fill:#f9f,stroke:#333,stroke-width:2px;
    style D fill:#f9f,stroke:#333,stroke-width:2px;
    style E fill:#bbf,stroke:#333,stroke-width:2px;
    style F fill:#bbf,stroke:#333,stroke-width:2px;
    style G fill:#bbf,stroke:#333,stroke-width:2px;
```

### After rebasing

```mermaid
graph TD;
    A1(Main Branch - Commit 1) --> B1(Main Branch - Commit 2);
    B1 --> C1(Main Branch - Commit 3);
    C1 --> D1(Main Branch - Commit 4);
    D1 --> E1(Feature Branch - Commit A');
    E1 --> F1(Feature Branch - Commit B');
    F1 --> G1(Feature Branch - Commit C');
    style A1 fill:#f9f,stroke:#333,stroke-width:2px;
    style B1 fill:#f9f,stroke:#333,stroke-width:2px;
    style C1 fill:#f9f,stroke:#333,stroke-width:2px;
    style D1 fill:#f9f,stroke:#333,stroke-width:2px;
    style E1 fill:#bbf,stroke:#333,stroke-width:2px;
    style F1 fill:#bbf,stroke:#333,stroke-width:2px;
    style G1 fill:#bbf,stroke:#333,stroke-width:2px;
```


## Stash

Stashing is the process of temporarily saving your changes in a working directory without committing them, allowing you to switch branches or perform other tasks without losing your progress. The changes are stored in a stack-like structure called the stash, enabling you to apply them later.

Once you've addressed the other task or switched branches, you can easily apply your stashed changes. Stashing doesn't delete your changes; instead, it provides a safe space to store them temporarily while you work on something else.

Stashing is done locally, and you can manage your stash entries with various Git commands.

It's important to note that when you apply a stash, conflicts can occur if the changes conflict with the current branch. In such cases, Git will alert you, and you'll need to resolve these conflicts before proceeding. You can either resolve the conflicts and apply the stash changes or drop the stash if it's no longer needed.

To apply a stash and handle any conflicts, follow these steps:

1. Use `git stash apply` to apply the stashed changes to your current working directory.
2. If conflicts arise, edit the conflicting file(s), resolve any discrepancies, and ensure the file(s) are correct.
3. Use `git add` to stage the resolved file(s).
4. Use `git commit` to finalize the changes if needed. Alternatively, use `git stash drop` to remove the stash entry once it's applied and no longer needed.


# Commands

| Command                       | Function of the command                                        |
| ----------------------------- | -------------------------------------------------------------- |
| `git status`                  | Displays the state of the working directory and the index      |
| `git log`                     | Shows the commit history                                       |
| `git diff`                    | Displays the differences between files                         |
| `git switch` / `git checkout` | Switches branches or restores files                            |
| `git add`                     | Adds modifications to the index                                |
| `git commit -m`               | Commits the changes with a message                             |
| `git merge`                   | Merges two branches                                            |
| `git push`                    | Sends local commits to the remote repository                   |
| `git pull`                    | Fetches and integrates changes from the remote repository      |
| `git rebase`                  | Reapplies commits on a new base                                |
| `git stash`                   | Temporarily stores modifications                               |
| `git branch`                  | Lists, creates, or deletes branches                            |
| `git clone`                   | Clones a remote repository into a local directory              |
| `git reset`                   | Resets the current HEAD to a specified commit                  |
| `git revert`                  | Creates a new commit that undoes the changes of a previous commit |


# Ressource
- https://beej.us/guide/bggit/


