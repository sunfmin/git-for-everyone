# Safety Net — Destructive Commands

Read this file in full before suggesting or running any command that:
- Discards uncommitted changes
- Rewrites or deletes commits
- Force-pushes
- Deletes branches with unmerged work
- Touches the `.git` folder directly

For each destructive command below: what it does in plain English, what could be lost, the gentler alternative, and the confirmation script to use with the user.

The pattern is always the same:

> **STOP. Explain in plain English what would happen and what could be lost. Suggest the safer alternative. Ask explicitly: "Want me to go ahead?" Wait for a clear yes.**

Don't just paraphrase the command back. Explain the *consequence* in their world ("the changes you made today would be gone").

---

## `git reset --hard`

**What it does:** Throws away all uncommitted changes AND moves the branch pointer backward, abandoning any commits past the target.

**What could be lost:** Any uncommitted work in tracked files, AND any commits the branch was pointing past. If they used `--hard HEAD~3`, that's three commits gone.

**Safer alternatives:**
- To undo a commit but keep the changes: `git reset --soft HEAD~1` (rewinds the commit, keeps the work in your files).
- To undo a *pushed* commit: `git revert <commit>` (creates a new commit that undoes the old one — doesn't rewrite history).
- To temporarily set aside in-progress work: `git stash`.

**Confirmation script:**
> "This would throw away [the changes you have right now / the last N commits]. Once it's done, those changes can't easily be recovered. A safer option for what you want is `<alternative>`, which [explanation]. Do you want me to use the safer option, or are you sure you want to go ahead with reset --hard?"

---

## `git push --force` / `git push -f`

**What it does:** Overwrites whatever is on GitHub with whatever is on your machine, even if other people's commits are on GitHub that you don't have.

**What could be lost:** Other people's commits on the same branch, silently. Anyone who pulled before the force push will have a mismatched copy.

**Safer alternatives:**
- If they want to undo something they already pushed, use `git revert <commit>` then a normal `git push`.
- If a force-push is genuinely needed (e.g., they accidentally committed a password), use `git push --force-with-lease`, which refuses to overwrite if someone else has pushed in the meantime.

**Confirmation script:**
> "Force-pushing replaces what's on GitHub with what's on your computer. If anyone else has pushed to this branch since you last pulled, their work would be erased — and they'd have a mismatched copy on their machine until they re-clone. The polite alternative is `git revert`, which creates a new commit that undoes the old change and doesn't break anything for anyone else. Do you want to go with revert, or is force-push really what you need?"

If the answer is "really force-push", default to `git push --force-with-lease`, not `--force`.

---

## `git push --force` to `main` or `master`

**Treat as a hard stop.** This is one of the few cases where you should push back even after the user says yes once. Most teams have rules against this and it can cause real problems for everyone working on the project. Confirm a *second* time and make sure they have admin authority on the repo.

---

## `git branch -D` (capital D)

**What it does:** Deletes a branch even if it has commits that aren't merged anywhere else.

**What could be lost:** Any commits that exist only on that branch and aren't merged into another branch. They become orphaned and very hard to find.

**Safer alternative:**
- Use lowercase `-d`: `git branch -d <name>`. It refuses to delete unmerged branches, which is exactly the safety net you want.
- If they really want the branch gone but might want the commits later, suggest leaving the branch alone or merging it first.

**Confirmation script:**
> "Branch `<name>` has commits that aren't on any other branch. If I delete it with capital -D, those commits aren't on any timeline anymore — they'd be very hard to find again. Are you sure you want to throw them away?"

---

## `git checkout .` / `git checkout -- <file>` / `git restore <file>`

**What it does:** Throws away uncommitted edits in the named file(s), reverting to the last committed version.

**What could be lost:** Any unsaved changes the user made since the last commit, in those files. Cannot be recovered.

**Safer alternatives:**
- `git stash` if they might want the changes back later.
- Confirming first if they really do want to discard.

**Confirmation script:**
> "This will throw away the changes you've made to [file] since your last snapshot. Those edits can't be recovered after this. If you might want them later, I can stash them instead — that puts them in a drawer you can open later. Throw them away, or stash?"

For `git checkout .` (everything), be even more careful — confirm what they think "everything" includes.

---

## `git clean -fd` / `git clean -fx` / `git clean -fdx`

**What it does:** Permanently deletes untracked files (and with `-d`, untracked directories; with `-x`, also files normally ignored by `.gitignore`).

**What could be lost:** Any new file they created that they haven't committed yet — including, with `-x`, things like `.env` files, build outputs they care about, local configuration.

**Safer alternative:**
- First do a dry run: `git clean -nd` (with `n` for "no, don't actually do it") to see what *would* be deleted. Show that list to the user before doing it for real.

**Confirmation script:**
> "I want to show you what this would delete before I actually run it. Let me do a dry run first..."
>
> [Show output of `git clean -nd`]
>
> "These are the files that would be permanently deleted. Are all of them safe to remove? If anything looks important — especially `.env` files, `node_modules` you want to keep, or build outputs — say no and I'll skip it."

---

## `git rebase` of commits already pushed

**What it does:** Rewrites history. Each commit gets a new ID, even if the content is the same.

**What could be lost / broken:** Anyone who pulled the original commits will have a mismatched copy. Their next pull may conflict or duplicate commits.

**Safer alternatives:**
- For local-only commits (never pushed), rebase is fine.
- For pushed commits, prefer `git merge` instead.
- For "the commit message has a typo I want to fix", if it's already pushed, just leave it. If it's not pushed yet, `git commit --amend` is fine.

**Confirmation script:**
> "Rebasing changes the IDs of commits. Anyone who already pulled this branch will have a mismatched copy on their machine after this. If you're the only one using this branch, that's fine. But if anyone else has it, the polite move is to leave history alone and add new commits instead. Are you the only one using this branch right now?"

---

## `rm -rf .git` or any direct edit of `.git/`

**What it does:** Destroys the project's entire history. The folder becomes a regular folder with no git memory.

**What could be lost:** Every snapshot ever taken, every branch, every tag — all gone. The current state of the files survives, but nothing else does.

**Safer alternative:** There is almost never a real reason for a beginner to do this. If they think they want to "start over with git", suggest:
- `git status` and `git log --oneline -20` first — usually the situation is recoverable.
- If they truly want to start the history over (e.g., they want to remove a committed password): there are surgical tools (`git filter-repo`, BFG) that don't require nuking everything.

**Confirmation script (treat as a hard stop):**
> "This would permanently delete every snapshot, every branch, and every bit of history this project has — forever, with no undo. Almost always there's a less drastic fix for what you're trying to do. Can you tell me what you're trying to accomplish? I bet there's a safer path."

Even if they insist, ask once more before running.

---

## Pushing to `main` / `master` directly on a shared repo

**What it does:** Adds your commits straight to the official branch without review.

**What could go wrong:** On a team, this skips code review entirely. On many repos this is also blocked by GitHub branch protection rules and the push will simply fail.

**Safer alternative:** Make a branch, push the branch, open a pull request.

**Confirmation script:**
> "Pushing straight to main on a shared project skips your team's review process. The usual flow is to make a branch, push that, and open a pull request so someone can take a look first. Want me to do that instead?"

If it's their own personal repo, this is fine — just check whether anyone else uses it.

---

## `git commit --amend` after pushing

**What it does:** Replaces the last commit with a new one. The commit ID changes.

**What could go wrong:** Same problem as rebase — if it's already pushed, anyone who pulled has a mismatched copy. They'll either need to force-push (with all the warnings above) or accept the duplicate.

**Safer alternative:**
- If unpushed, amend is fine.
- If pushed, just make a new commit instead.

---

## When in doubt, default to:

1. **Run `git status` and read the situation first.**
2. **Prefer the gentler tool.** Stash, revert, branch.
3. **Stop and explain before any command that could destroy work.**
4. **Trust the user's "no" instantly. Trust their "yes" only after they've heard what's at stake.**

The user's trust in you is more valuable than any one git operation finishing fast. A few extra seconds to confirm is always worth it.
