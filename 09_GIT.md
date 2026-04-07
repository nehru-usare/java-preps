# 09. GIT (Version Control & CI/CD)

## 09.01. Git Merge vs Git Rebase.
**Concept Summary:** Two ways to integrate changes from one branch into another. 

**Detailed Answer:**
1. **Merge:** Creates a new "Merge Commit" that ties the two branches together. It preserves the history of both branches exactly as they happened. 
2. **Rebase:** "Replays" your local commits on top of the target branch. It rewrites the commit history to make it look like you started your work after the target branch's latest commit.

**Internal Working:**
Merging creates a non-linear history (spaghetti graph). Rebasing creates a clean, linear history. However, **Rebasing is dangerous on public branches** because it changes commit hashes, which will break other developers' local repos.

**Real-Time Project Example / Best Practices:**
In our team, we have a strict policy: "Rebase your local feature branch against main daily, but **Merge** your feature branch into main using a Squash-Merge PR." This gives us the best of both worlds: a clean, linear main branch with zero "Merge branch 'main' into feature" noise.

---

## 09.02. What is "Git Squashing"?
**Concept Summary:** Combining multiple small commits into a single, clean commit before merging into the main branch.

**Detailed Answer:**
During development, you might have 10 messy commits like "Fix typo", "WIP", "Update tests". Squashing merges all 10 into one clean commit: "FEAT-123: Implement User Registration Logic".

**Real-Time Project Example / Best Practices:**
We use "Squash and Merge" in GitHub. This keeps our main branch history incredibly clean. Instead of 5,000 messy commits, we see one commit per pull request, making it easy to use git revert if a feature breaks production.

---

## 09.03. Explain Git Forking vs Branching.
**Concept Summary:** Two different workflows for collaborating on code.

**Detailed Answer:**
1. **Branching:** Everyone works in the same repository but on different isolated lines of code. Commonly used in private company projects.
2. **Forking:** You create a complete copy of the entire repository under your own account. Commonly used in Open Source (like the Spring Framework) where the owner doesn't want everyone to have direct write access.

---

## 09.04. How to recover a "Deleted Branch" or "Lost Commit"? (Git Reflog).
**Concept Summary:** Finding work that was accidentally deleted or lost during a bad rebase.

**Detailed Answer:**
Git never truly deletes anything immediately. It keeps a history of every time your HEAD moved in the **Reflog**. 
1. Run git reflog.
2. Find the SHA of the commit right before you deleted the branch.
3. Run git checkout -b recovered-branch <SHA>.

**Real-Time Project Example / Production Challenges:**
A developer accidentally did a git reset --hard and lost 4 hours of work. They thought it was gone forever. I used git reflog to find the commit hash of their "lost" work and restored it in 30 seconds.

---

## 09.05. Git Stash: How to save work without committing.
**Concept Summary:** A temporary storage area for uncommitted changes (WIP) when you need to switch branches urgently.

**Detailed Answer:**
If you're half-way through a feature and your boss asks you to fix a bug in main, you can't commit your broken code.
1. git stash: Saves your changes and cleans your working directory.
2. Switch to main, fix the bug, and commit.
3. Switch back and run git stash pop: Restores your WIP changes and deletes the stash.

**Best Practices:**
I always use git stash save "Work on logic X" so I can identify which stash is which if I have multiple uncommitted tasks.

---

## 06. Git Cherry-pick: Moving a specific commit.
**Concept Summary:** Applying a single commit from one branch onto another branch.

**Detailed Answer:**
If you fixed a critical bug in the 2.0 branch, but you also need that exact same fix in the 1.0 (Legacy) branch, you don't want to merge the whole branch.
1. git log (find the bugfix SHA).
2. git checkout v1.0.
3. git cherry-pick <SHA>.

**Production Challenges:**
Cherry-picking can lead to duplicate commits and merge conflicts if the surrounding code has diverged too much. Use it sparingly, only for critical patches.

---

## 09.07. Git Reset: Soft vs Hard vs Mixed.
**Concept Summary:** Moving the branch pointer backward to a specific commit.

**Detailed Answer:**
1. **--soft:** Moves the pointer but **keeps your changes** staged in the index. Great for squashing manually.
2. **--mixed (Default):** Moves the pointer and **unstages** your changes, but keeps the files on disk.
3. **--hard:** Moves the pointer and **deletes all changes** from your disk. **Danger:** Irreversible loss of uncommitted code!

---

## 09.08. What is a "Detached HEAD"?
**Concept Summary:** When you checkout a specific commit hash rather than a branch name.

**Detailed Answer:**
You are "Looking at the past" but you are not on any branch. If you make a commit in this state, it will be lost as soon as you checkout main again (unless you create a branch there).

**Real-Time Project Example:**
This happens in CI/CD pipelines (like Jenkins). Jenkins checkouts the specific commit SHA to build the code. This ensures the build is exactly based on that commit, even if more commits are pushed to the branch while the build is running.

---

## 09.09. Resolving Merge Conflicts.
**Concept Summary:** When two developers modify the same line in the same file and Git doesn't know which one to keep.

**Detailed Answer:**
1. Open the file. Look for <<<<<<< HEAD (your change) and >>>>>>> <branch> (their change).
2. Manually edit the file to the "Combined" correct state.
3. git add and git commit.

**Best Practices:**
Pull from main daily! Conflicts are easy to resolve if the code has only diverged by 10 lines. They are a nightmare if you wait 2 weeks and the code has diverged by 500 lines.

---

## 09.10. Git Hooks: Automating checks.
**Concept Summary:** Scripts that run automatically before a git action (like pre-commit or pre-push).

**Detailed Answer:**
We use a tool called **Husky**. Our pre-commit hook runs mvn checkstyle:check and mvn test. If a developer has a lint error or a failing test, Git **prevents them from committing**. 

**Real-Time Project Example / Production Challenges:**
This significantly improved our code quality. Before Git Hooks, developers would push broken code to GitHub, and our CI pipeline would fail 30 minutes later. Now, the failure happens on the dev's machine in 2 seconds.

---

## 09.11. Git Tagging: Versioning your releases.
**Concept Summary:** Creating a permanent, named marker for a specific point in the history (e.g., 1.2.0).

**Detailed Answer:**
- **Annotated Tags:** git tag -a v1.0 -m "Release version 1.0". Stores who tagged it and when.
- **Lightweight Tags:** Just a pointer to a commit.

**Real-Time Project Example:**
When we deploy to production, our Jenkins job automatically creates a Git Tag. This allows us to say: "Production is currently running version 2.4.1". If we need to debug a prod bug, we git checkout v2.4.1 to get the exact code that is currently live.

---

## 09.12. Pull Requests (PR) vs Merge Requests (MR).
**Concept Summary:** The human process of reviewing code before it enters the principal branch.

**Detailed Answer:**
A PR is a request to merge your feature branch. It provides a UI for:
1. **Code Review:** Senior devs leave comments.
2. **CI Checks:** Showing if tests passed.
3. **Approval:** Requiring 2 "Approve" votes before the merge button is enabled.

---

## 09.13. Git "Clean": Removing untracked files.
**Concept Summary:** Cleaning up your local folder from temporary files (like .log or .tmp) that aren't in .gitignore.

**Detailed Answer:**
git clean -fd deletes all directories and files that aren't tracked by Git. Useful when your build process left a bunch of messy artifacts and you want a "Fresh start".

---

## 09.14. Git Flow vs GitHub Flow.
**Concept Summary:** Two different strategies for managing branches.

**Detailed Answer:**
1. **Git Flow:** Complex. Uses master, develop, eature, elease, and hotfix branches. Best for large, scheduled software releases.
2. **GitHub Flow:** Simple. Only main and eature branches. You merge to main as soon as the feature is ready. Best for "Continuous Deployment" and modern web apps.

**Real-Time Project Example / Best Practices:**
We use a modified **GitHub Flow**. We keep it simple to move fast, but we protect our main branch with strict PR rules and mandatory automated tests.

---

## 09.15. How to undo the "Last Commit"?
**Concept Summary:** Fixing a mistake in your most recent work.

**Detailed Answer:**
1. **If you just want to change the message:** git commit --amend.
2. **If you forgot to add a file:** git add <file> followed by git commit --amend.
3. **If you want to un-commit entirely:** git reset --soft HEAD~1. Your changes are back in the "Staged" area.
