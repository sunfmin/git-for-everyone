# Recipes — "I want to do X"

Common scenarios mapped to the exact commands. Each recipe includes:
- A plain-English narration of what's happening
- The commands in order
- What to celebrate when it works

Always narrate each step before running it. Always run `git status` first if you're not sure what state the user's repo is in — its output tells you a lot.

---

## "I want to save my work"

The user has made some changes and wants to save a snapshot.

1. **Look around first.** Run `git status` and translate the output. Tell the user which files have changes.
2. **Put the changes in the waiting room.**
   ```
   git add .
   ```
   *"This puts every changed file into the waiting room for the snapshot."*
   (If they only want to save *some* of the changes, use `git add <file>` for each.)
3. **Take the snapshot.**
   ```
   git commit -m "short description of what changed"
   ```
   *"This saves the snapshot with a little note attached."*
4. **Celebrate.** "Nice — your work is saved. It's in your project's history now and won't get lost."

If they also want to put it on GitHub, follow with the "share my work online" recipe.

---

## "I want to share my work online" / "send it to my teammate"

After committing, push to GitHub.

1. Make sure they have at least one commit (`git log --oneline -1` — if it errors, they need to commit first).
2. Check whether the repo already has a GitHub remote: `git remote -v`. If nothing comes back, they don't have a GitHub repo yet — go to "start a new project on GitHub from a folder I have."
3. **Push.**
   ```
   git push
   ```
   *"This uploads your snapshots to GitHub so your teammate can see them."*
4. If git complains "no upstream branch", run `git push -u origin <current-branch-name>`. Explain: *"This is just telling git which GitHub branch yours connects to — only needed the first time."*
5. **Celebrate.** "Your changes are on GitHub. You can send your teammate the repo URL and they'll see them."

---

## "I want to get the latest version" / "update my copy"

Someone else pushed changes and the user wants them.

1. Run `git status` first. If they have unsaved changes, suggest committing or stashing first — pulling on top of unsaved work can cause conflicts.
2. **Pull.**
   ```
   git pull
   ```
   *"This downloads the latest snapshots from GitHub and brings them into your copy."*
3. If there are no conflicts, celebrate: "All caught up."
4. If there are conflicts, go to "I have a merge conflict."

---

## "I want to start a new project on GitHub from a folder I have"

The user has a folder of files locally and wants to put it on GitHub.

1. Make sure they're in the right folder.
2. **Turn the folder into a repo.**
   ```
   git init
   ```
   *"This tells git to start tracking history for this folder."*
3. **Take the first snapshot.**
   ```
   git add .
   git commit -m "first commit"
   ```
   *"Putting all the files in the waiting room and saving the first snapshot."*
4. **Create a GitHub repo and connect it.** Use `gh` (much easier for beginners than the GitHub website):
   ```
   gh repo create --source=. --public --push
   ```
   *"This creates a new public repo on GitHub and uploads everything in one go. Use `--private` instead of `--public` if you want it private."*
5. If `gh` isn't installed or they aren't signed in, walk through `gh auth login` (see `github-flows.md`).
6. **Celebrate.** "Your project is live on GitHub. The link is in the output above."

---

## "I want to get a copy of someone's project from GitHub"

1. Get the repo URL (e.g., `https://github.com/owner/repo` or the `git@github.com:owner/repo.git` form).
2. **Clone it.**
   ```
   gh repo clone owner/repo
   ```
   or
   ```
   git clone https://github.com/owner/repo.git
   ```
   *"This downloads a full copy of the project to your computer, including its history."*
3. They'll get a new folder named after the repo. Tell them to `cd` into it.
4. **Celebrate.** "You've got a copy. Any changes you make stay on your computer until you push them — and you can only push if the owner gave you access."

---

## "I want to see what I've changed"

1. **Files that changed:**
   ```
   git status
   ```
2. **The actual line-by-line changes:**
   ```
   git diff
   ```
3. Translate the output. `+` lines are additions, `-` lines are deletions.

---

## "I want to undo my unsaved edits to a file"

The user changed a file but hasn't run `git add` or `git commit` yet, and wants to throw the changes away.

⚠️ **This is destructive — uncommitted edits cannot be recovered.** Stop and confirm.

> "I can throw away your unsaved changes to `that-file.txt` and put it back to how it was at your last snapshot. This can't be undone — those edits will be gone forever. Want me to go ahead?"

If yes:
```
git restore <file>
```
*"This puts that file back to how it looked at the last snapshot."*

If they want to undo *all* unsaved edits, the same applies — confirm first, then `git restore .`. If they're not 100% sure they want to throw away the changes, suggest `git stash` instead so the edits are saved into a drawer and can be brought back later.

---

## "I want to undo a commit I just made"

It depends on whether they pushed it.

### If they have NOT pushed yet

The cleanest way is to undo the commit but keep the changes in their files (so they can fix and re-commit):
```
git reset --soft HEAD~1
```
*"This rewinds by one snapshot but keeps all your changes — like pressing undo on the snapshot itself."*

This is safe because nothing is destroyed.

### If they HAVE already pushed

⚠️ **Don't rewrite shared history.** Use `git revert` instead — it makes a *new* snapshot that undoes the changes from the old one, so the history stays intact.

```
git revert HEAD
```
*"This creates a new snapshot that undoes whatever the last one did, instead of pretending it never happened."*

Then `git push`.

Why this matters: rewriting pushed history (with `reset --hard` and `push --force`) breaks things for anyone else who already pulled the original commit. Revert is the polite way.

---

## "I want to try something without breaking anything"

Make a branch.

1. **Create and switch to a new branch.**
   ```
   git switch -c experiment
   ```
   *"This creates a new parallel timeline called 'experiment' and moves you onto it. Anything you do here won't affect the main timeline."*
2. They can commit freely on the experiment branch.
3. To go back to main without keeping the experiment: `git switch main`. The experiment branch is still there if they want it.
4. To bring the experiment's changes back into main: `git switch main` then `git merge experiment`.
5. To throw the experiment away: see "I want to delete a branch."

---

## "I want to set my work aside for a moment" / stash

1. **Stash:**
   ```
   git stash
   ```
   *"This puts your in-progress changes into a drawer so your folder is clean. They're not gone — just set aside."*
2. They can now switch branches, pull, etc., with a clean working directory.
3. **Bring it back:**
   ```
   git stash pop
   ```
   *"This takes your changes back out of the drawer and applies them again."*

---

## "I want to delete a branch"

If the branch is fully merged into main, it's safe:
```
git branch -d <branch-name>
```
*"This deletes the branch. Lowercase -d means git will refuse if there's unmerged work, which is a good safety net."*

If the user wants to delete a branch that has unmerged work, the command is `git branch -D` (capital D). **This is destructive.** Stop and confirm:

> "Branch `<name>` has commits that aren't merged anywhere else. If we delete it now, those commits are essentially lost — they'll be hard to find again. Are you sure you want to throw them away? If you might want them later, we can leave the branch alone or merge it first."

---

## "I cloned the wrong thing" or "the GitHub URL changed"

Update the remote URL:
```
git remote set-url origin <new-url>
```
*"This points your repo at a different GitHub address."*

---

## "I have a merge conflict"

This happens when git tried to combine two sets of changes and found the same line edited two different ways.

1. **Stay calm.** This is normal and not a sign anything is broken.
2. **List the conflicted files:**
   ```
   git status
   ```
   Files under "Unmerged paths" are the ones that need attention.
3. **Open each conflicted file.** You'll see blocks like:
   ```
   <<<<<<< HEAD
   your version
   =======
   their version
   >>>>>>> branch-name
   ```
4. **Decide what the file should look like.** Edit it to the correct final version and delete all the `<<<<<<<`, `=======`, and `>>>>>>>` lines.
5. **Mark each fixed file as resolved:**
   ```
   git add <file>
   ```
6. **Finish:**
   ```
   git commit
   ```
   Git will pre-fill the commit message — they can just save and close.
7. **Celebrate.** "You just resolved your first merge conflict — that's a real milestone."

If they want to give up partway through:
```
git merge --abort
```
*"This cancels the merge and puts everything back to how it was before we started."*

---

## "I want to see what I've done recently"

```
git log --oneline -20
```
*"This shows the last 20 snapshots, one per line."*

Each line is a commit — short ID, then the commit message.

---

## "I want to work on someone else's project and propose a change"

This is the fork → branch → PR flow. Full walkthrough is in `github-flows.md` under "Forking and contributing to someone else's project."

---

## "I want to open a pull request"

Full walkthrough is in `github-flows.md` under "Opening a pull request."

The fast version, when the user is on a branch with commits pushed to their fork or branch:
```
gh pr create --fill
```
*"This opens a pull request and pre-fills the title and description from your commit messages."*

---

## "git is asking for my username and password and the password isn't working"

GitHub stopped accepting account passwords for git operations a while ago. The easy fix is `gh auth login` — once. Walkthrough in `github-flows.md`.

---

## "I think I broke something"

Reassure first. Most "broken" git states are recoverable. Then:

1. **Take a deep breath together.** Tell them: "Almost everything in git is recoverable. We'll figure this out."
2. Run `git status` and translate the output.
3. Run `git log --oneline -10` to see recent history.
4. **Don't run anything destructive until you understand the situation.**
5. Walk them through what you see and what the next step is.

If commits seem "lost" (e.g., they accidentally reset), `git reflog` can usually find them — it's a record of every move HEAD has made recently. Mention it as the secret undo button.
