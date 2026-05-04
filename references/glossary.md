# Plain-English Glossary

Every common git and GitHub term, explained the way you'd explain it to a friend over coffee. Lead with the analogy, then name the term.

When the user asks "what is X" or you're about to use a term you haven't introduced yet, find it here and use this phrasing.

---

## Repository (repo)

A folder that remembers its own history. Every time you save a snapshot, the repository keeps it forever, so you can look back at any point in time. "Repository" is just the technical word — most people shorten it to "repo".

## Commit

A saved snapshot of your project at a moment in time, kind of like saving your progress in a video game. Each commit has a short message you write ("added the login button", "fixed the typo on the homepage") so future-you can remember what changed and why.

## Commit message

The short note you attach to each snapshot explaining what changed. A good commit message is one short sentence written in the present tense ("add login button", not "added login button" or "I added the login button last night"). Don't worry about getting it perfect — you can do better next time.

## Branch

A parallel timeline. Imagine you want to try a wild idea, but you don't want to risk messing up the main version of your project. A branch lets you split off a copy, mess with it freely, and either bring the changes back later or throw the branch away. The "main" timeline is usually called `main` (older repos call it `master`).

## main / master

The default timeline of the project — the one that's considered the "official" version. Most projects today use `main`. Older projects use `master`. They mean the same thing.

## HEAD

A pointer that says "you are here." It tells git which commit you're currently looking at. You almost never need to think about HEAD directly, but it shows up in some error messages.

## Working directory / working tree

The actual files in your folder, the way they currently look on your computer. This is what you see when you open the folder in Finder.

## Staging area (also called the "index")

A waiting room for changes. When you're ready to take a snapshot, you first decide which changes go in (`git add`), then you take the snapshot (`git commit`). The waiting room is called the staging area. It exists so you can group related changes into one tidy snapshot instead of one giant mess.

A simpler way to say it: "this is where you put the changes you want to include in your next snapshot."

## git add

The act of putting changes into the waiting room (staging area) so they'll be included in the next snapshot.

## git commit

Taking the snapshot. After this, your changes are saved into the project's history forever (or until you deliberately remove them).

## Remote

A copy of the repository that lives somewhere other than your computer — usually on a website like GitHub. The remote is how you share work with other people. You can have more than one remote, but most of the time there's just one and it's called `origin`.

## origin

The default name for "the main copy of this project that lives on GitHub" (or wherever it's hosted). Whenever git mentions `origin`, it means the remote. You can rename it, but almost no one does.

## upstream / downstream

If you copied (forked) a project, the *original* project is "upstream" and your copy is "downstream." Think of it like a river — the original is up at the source, your copy is further down. You only really hear these terms when you've forked a project and want to pull in updates from the original.

## Push

Upload your snapshots from your computer to the remote (e.g., GitHub) so other people can see them.

## Pull

Download new snapshots from the remote to your computer. `git pull` is actually two things in one: it fetches new changes *and* merges them into your current branch.

## Fetch

Just download — don't merge. Fetch is the "let me peek at what's new without touching my stuff yet" version of pull. Most beginners can ignore it and just use `git pull`.

## Merge

Bring two timelines together. If you made changes on a branch and want them back in `main`, you merge the branch into `main`. Sometimes git merges things automatically; sometimes it asks for your help (a merge conflict).

## Merge conflict

When git tries to merge two timelines and finds that the same line in the same file was changed in two different ways, it doesn't know which one to keep — so it stops and asks you. Conflicts look scary but they're a normal part of working with others. There's a recipe for resolving them in `recipes.md`.

## Rebase

A different way of combining branches. Instead of stitching two timelines together (merge), rebase pretends your changes were made on top of the latest main, replaying them one at a time. It results in a cleaner history but is more dangerous when commits have already been shared. Beginners should default to merge.

## Pull request (PR)

A request that says "hey, please review my changes and merge them into the main project." Pull requests live on GitHub, not in git itself. They're how teams review each other's work before it goes into the official version.

(Confusingly, "pull request" doesn't really involve `git pull`. Just think of it as "a proposed change you want someone to accept.")

## Fork

A copy of someone else's project that lives in your own GitHub account. You fork a project when you want to suggest changes to a project you don't own — you fork it, make changes in your fork, then open a pull request back to the original. Cloning is for projects you can write to directly; forking is for projects you can't.

## Clone

Download a full copy of a repository to your computer, including all of its history. This is how you get someone else's project onto your machine for the first time.

## Stash

A drawer where you can temporarily set aside your in-progress changes. Useful when you want to switch to something else but you're not ready to commit yet.

## Tag

A bookmark for a specific commit. Usually used to mark releases ("v1.0", "v2.0"). Beginners can mostly ignore tags.

## .gitignore

A list of files git should pretend don't exist — passwords, build artifacts, system files, etc. If you ever wonder "why isn't git tracking this file", check whether it's in `.gitignore`.

## .git folder

A hidden folder inside every repository. It's where git keeps all the history and machinery. Don't touch it. Deleting it removes all of the project's history.

## Conflict marker

When you have a merge conflict, git inserts these lines into the file:

```
<<<<<<< HEAD
your version
=======
their version
>>>>>>> branch-name
```

You resolve the conflict by editing the file to look the way you want it to look, then deleting all of those marker lines.

## Detached HEAD

A scary-sounding state that just means "you're looking at a specific commit instead of being on a branch." Nothing is broken. The fix is usually to switch back to a branch (`git switch main`).

## SSH key / personal access token

Two different ways to prove to GitHub that you are who you say you are when pushing or pulling. The easiest path for beginners today is `gh auth login`, which handles all of this for you. The walkthrough is in `github-flows.md`.

## origin/main vs main

`main` is your local copy of the main branch. `origin/main` is your most recent local *snapshot* of GitHub's copy of the main branch. They can drift apart — for example, if a teammate pushed a change you haven't pulled yet, `origin/main` will be behind GitHub's actual main until you `git fetch`.

## Working tree clean

When git says "working tree clean", it means: no unsaved changes, nothing in the waiting room. Everything is committed. This is a good thing.
