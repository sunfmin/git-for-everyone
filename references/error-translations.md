# Error Translations

When the user pastes a git error or you see one in command output, **don't repeat it back at them**. Translate it into plain English. Tell them:
1. What this actually means.
2. That they aren't in trouble — git is just communicating.
3. The next step.

Find the matching error below. If you don't see it here, follow the same pattern: explain what it means in everyday words, reassure that nothing is broken, suggest the next step.

---

## `fatal: not a git repository (or any of the parent directories): .git`

**What it means:** "This folder isn't a git project yet."

**Reassure:** Nothing is wrong — git just doesn't know about this folder yet.

**Next step:**
- If they meant to be in a git project: they're probably in the wrong folder. `pwd` to see where they are, then `cd` into the right one.
- If they want to start tracking this folder: `git init`.

---

## `Your branch is ahead of 'origin/main' by N commits.`

**What it means:** "You have N snapshots on your computer that aren't on GitHub yet."

**Reassure:** This is totally normal. It just means you have local work that hasn't been pushed.

**Next step:** `git push` if they want to share. Or keep working — it's fine to be ahead.

---

## `Your branch is behind 'origin/main' by N commits, and can be fast-forwarded.`

**What it means:** "There are N new snapshots on GitHub that you don't have on your computer yet, and they slot in cleanly."

**Reassure:** Everything is fine — someone else has been pushing while you weren't pulling.

**Next step:** `git pull`.

---

## `Your branch and 'origin/main' have diverged, and have N and M different commits each, respectively.`

**What it means:** "You and GitHub each have new snapshots the other doesn't have."

**Next step:** `git pull` will merge them together. If there are conflicts, see the merge-conflict recipe.

---

## `Updates were rejected because the remote contains work that you do not have locally.`

**What it means:** "GitHub has changes you don't have, so I can't safely upload yours yet — yours might overwrite theirs."

**Reassure:** Git is *protecting* you here. It's a good thing.

**Next step:** `git pull` first to combine the changes, then `git push`.

⚠️ Do **not** suggest `git push --force` — that's exactly the case where force-push would erase someone else's work. See `safety-net.md`.

---

## `Merge conflict in <file>`

**What it means:** "Git tried to combine two versions of `<file>` and found the same line edited two different ways. It needs your help deciding which version to keep."

**Reassure:** This is normal when working with others. You did not break anything.

**Next step:** Walk them through the merge-conflict recipe in `recipes.md`.

---

## `fatal: refusing to merge unrelated histories`

**What it means:** "These two repos don't share any history, so I'm not sure they're meant to be combined."

**This usually happens when:** Someone created a brand-new repo on GitHub *with* a README and then tried to push their existing local repo into it.

**Next step:**
- If they *do* want to combine them: `git pull origin main --allow-unrelated-histories`. Explain: "This tells git: yes, I know they don't share history, please combine them anyway."
- If they didn't mean to do this: take a step back and figure out what they actually want.

---

## `You are in 'detached HEAD' state.`

**What it means:** "You're looking at a specific snapshot instead of being on a branch. Anything you do here won't be on any branch unless you make one."

**Reassure:** Sounds scary, isn't. Nothing is broken.

**Next step:**
- To get back to normal: `git switch main` (or whichever branch they want).
- If they want to keep what they did here: `git switch -c new-branch-name` to turn the current spot into a branch.

---

## `error: pathspec '<file>' did not match any files`

**What it means:** "I can't find a file by that name."

**Next step:** Check the spelling and the current folder. `ls` to see what's actually there. `git ls-files` to see what git knows about.

---

## `error: Your local changes to the following files would be overwritten by checkout`

**What it means:** "If I switch branches right now, your unsaved changes would get clobbered. I'm stopping to protect you."

**Reassure:** This is git looking out for you.

**Next step:**
- If they want to keep the changes and bring them along: `git stash`, switch, `git stash pop`.
- If they want to commit the changes first: do that, then switch.
- If they want to throw the changes away: confirm first (it's destructive — see `safety-net.md`).

---

## `nothing to commit, working tree clean`

**What it means:** "There's nothing new to save — everything is already committed."

**Reassure:** This is good news.

**Next step:** Depends what they were trying to do. If they thought they had unsaved changes, the changes might have been in a different folder, or already committed.

---

## `Please commit your changes or stash them before you switch branches.`

**What it means:** Same as "Your local changes would be overwritten by checkout" — git is protecting unsaved work.

**Next step:** Same options — commit, stash, or (with confirmation) discard.

---

## `Permission denied (publickey).`

**What it means:** "GitHub doesn't recognize your computer."

**Next step:** Easiest fix is `gh auth login`. Walkthrough is in `github-flows.md`.

If they want to keep using SSH, they need to add an SSH key to their GitHub account, but `gh auth login` handles all of this automatically and is the gentler path.

---

## `fatal: Authentication failed for 'https://github.com/...'`

**What it means:** "GitHub didn't accept your username/password."

**Common cause:** GitHub no longer accepts account passwords for git pushes/pulls. Old tutorials still tell people to use their password — that doesn't work anymore.

**Next step:** `gh auth login`. Walkthrough is in `github-flows.md`. After signing in once, this should never come up again.

---

## `fatal: remote origin already exists.`

**What it means:** "You're trying to add a GitHub remote, but this repo already has one."

**Next step:**
- If they want to *change* the URL: `git remote set-url origin <new-url>`.
- If they want to *see* the current URL: `git remote -v`.

---

## `fatal: not possible to fast-forward, aborting.`

**What it means:** "The pull would require me to merge two diverged timelines, but the settings say I shouldn't."

**Next step:** `git pull --no-ff` to allow a merge, or check `git config pull.rebase` to see what's configured.

For most beginners: `git pull --no-ff` is the fix.

---

## `error: failed to push some refs to '...'` followed by `(non-fast-forward)`

**What it means:** Same as "Updates were rejected because the remote contains work that you do not have locally." Pull first, then push.

---

## `fatal: cannot do a partial commit during a merge.`

**What it means:** "You're in the middle of a merge — finish the merge before committing other things."

**Next step:**
- Finish resolving the merge: `git add <files>`, then `git commit`.
- Or abort the merge: `git merge --abort`.

---

## `hint: You have divergent branches and need to specify how to reconcile them.`

**What it means:** "Both your branch and GitHub's have new commits, and I want you to decide how to combine them."

**Next step:** For beginners, the clearest is:
```
git config --global pull.rebase false
```
*"This sets the default to 'merge' — the simplest behavior. You only need to do it once."*

Then `git pull` will work.

---

## `LF will be replaced by CRLF` / `CRLF will be replaced by LF`

**What it means:** "I'm converting line endings between Mac/Linux style and Windows style."

**Reassure:** This is just git noise, not an error. You can ignore it.

---

## `error: Untracked working tree file '<file>' would be overwritten by merge.`

**What it means:** "Pulling would create a file with the same name as one you already have — and yours isn't tracked, so I won't risk overwriting it."

**Next step:**
- If your local file is important: rename it (`mv <file> <file>.backup`) and pull again.
- If it's not important: delete it and pull again.

---

## When you don't recognize the error

Follow the same pattern:
1. Find the *one* sentence in the error that says what happened. Skip the "fatal:" and the line numbers.
2. Translate it into "Git is telling you that..."
3. Suggest a non-destructive next step.
4. If you're not sure, run `git status` to gather more info before suggesting anything.

The key is: never just paste the error back. The whole point of this skill is to take the scary out of git.
