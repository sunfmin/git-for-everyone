# GitHub Flows

Walkthroughs for everything that involves github.com — signing in, cloning, pushing a folder to a new repo, opening a pull request, forking, and opening issues.

These flows assume the `gh` CLI is installed. It's by far the gentlest path for beginners — it handles auth, opens browsers when needed, and pre-fills things from sensible defaults. If `gh` isn't installed, the user can get it from https://cli.github.com — show them that link.

---

## First-time auth: `gh auth login`

The first GitHub action a beginner takes will need them to sign in. This walkthrough handles that *once* and then everything else just works.

1. Tell them what's about to happen:
   > "We're going to sign in to GitHub from your terminal. It'll ask you a few questions, then open your browser for the actual login. After this, you won't need to do it again."

2. Run:
   ```
   gh auth login
   ```

3. Walk them through the prompts:
   - **"What account do you want to log into?"** → `GitHub.com` (almost always).
   - **"What is your preferred protocol for Git operations?"** → `HTTPS` is the easiest. SSH works too but requires more setup.
   - **"Authenticate Git with your GitHub credentials?"** → `Yes`. This is the magic step that makes future `git push` and `git pull` Just Work, no password needed.
   - **"How would you like to authenticate GitHub CLI?"** → `Login with a web browser`. It will print a one-time code and open your browser. Paste the code, click Authorize.

4. When you see "✓ Logged in as <username>" — celebrate. "You're signed in. From now on git will be able to push and pull from GitHub without asking for a password."

If they hit `Permission denied (publickey)` or `Authentication failed` errors later, the fix is almost always to run `gh auth login` again or check `gh auth status`.

---

## Clone a repo

The friendliest version, if they have the URL or owner/repo:

```
gh repo clone owner/repo
```

This works whether the repo is public or private (as long as they have access).

If they only have the URL:
```
git clone https://github.com/owner/repo.git
```

After cloning, they'll have a new folder. Tell them to `cd` into it.

---

## Push an existing folder to a brand-new GitHub repo

The user has files locally — maybe a project they've been working on — and wants to put it on GitHub.

1. Make sure they're inside the folder.
2. **Make it a git repo** (if it isn't already):
   ```
   git init
   git add .
   git commit -m "first commit"
   ```
   Narrate each step.
3. **Create the GitHub repo and push, all at once:**
   ```
   gh repo create --source=. --public --push
   ```
   Or, if they want it private:
   ```
   gh repo create --source=. --private --push
   ```
   *"This creates a brand-new repo on GitHub with the same name as your folder, and uploads everything in one shot."*
4. The output will include the new repo's URL. Show it to them.
5. Celebrate: "Your project is on GitHub! You can share that link with anyone."

If `gh` isn't installed or they aren't signed in, walk them through `gh auth login` first.

The harder old-school way (only if they specifically can't use `gh`):
1. Create the repo on github.com manually (empty — no README).
2. Copy the URL.
3. `git remote add origin <url>`
4. `git branch -M main`
5. `git push -u origin main`

`gh repo create` does all of that in one command, which is why it's the recommended path for beginners.

---

## Opening a pull request

A pull request is a proposed change waiting for someone to review and merge it. The flow:

1. Make sure they're on a **branch** (not `main`). If they're not, make one:
   ```
   git switch -c my-change
   ```
2. They make their changes, commit them.
3. Push the branch:
   ```
   git push -u origin my-change
   ```
4. Open the PR:
   ```
   gh pr create --fill
   ```
   *"This opens a pull request and pre-fills the title and description from your commit messages. Press Enter through the prompts to accept the defaults."*
5. The output gives them a URL. They can share it with reviewers.
6. Celebrate: "PR is up! Reviewers can leave comments on it. When everything's good, someone can click Merge to bring your changes into main."

If they want to write the title and description by hand instead of `--fill`, just `gh pr create` and answer the prompts.

To check the status of their PR later:
```
gh pr status
```

To see comments people left:
```
gh pr view --comments
```

---

## Forking and contributing to someone else's project

You fork when you want to suggest a change to a project you don't have write access to.

1. **Fork the repo into your own account:**
   ```
   gh repo fork owner/repo --clone
   ```
   *"This makes a copy of the project under your GitHub account, and downloads it to your computer in one step."*
2. `cd` into the new folder.
3. **Make a branch for your change:**
   ```
   git switch -c fix-the-typo
   ```
4. Make changes, commit, push:
   ```
   git add .
   git commit -m "fix typo on homepage"
   git push -u origin fix-the-typo
   ```
5. **Open a pull request to the original project:**
   ```
   gh pr create --fill
   ```
   `gh` notices it's a fork and offers to send the PR to the original repo. Confirm.
6. Celebrate: "You just opened your first PR on someone else's project — that's a real open-source moment."

To pull in updates from the original project later (since their main keeps moving while you work):
```
gh repo sync
```
*"This updates your fork on GitHub to match the latest from the original."*

---

## Opening an issue

Issues are how you report bugs or suggest features on a project.

```
gh issue create
```

`gh` will prompt for a title and open your editor for the body. Easy.

To see existing issues:
```
gh issue list
```

To view one:
```
gh issue view 42
```

---

## Common `gh` commands worth knowing

A short cheat sheet — narrate each one when you use it for the first time.

| Command | What it does |
|---|---|
| `gh auth login` | Sign in to GitHub from the terminal. Once. |
| `gh auth status` | Check if you're signed in. |
| `gh repo create` | Make a new repo on GitHub. |
| `gh repo clone owner/repo` | Download a copy of a repo. |
| `gh repo fork owner/repo --clone` | Fork *and* clone in one step. |
| `gh repo sync` | Pull updates from the original into your fork. |
| `gh repo view --web` | Open the current repo on github.com. |
| `gh pr create --fill` | Open a PR with auto-filled title/body. |
| `gh pr status` | Check on your PRs. |
| `gh pr view --web` | Open the current PR on github.com. |
| `gh pr checkout 42` | Try out PR #42 locally. |
| `gh issue create` | Open a new issue. |
| `gh issue list` | See open issues. |

---

## When `gh` isn't an option

If `gh` isn't installed and the user can't install it:
- For auth: GitHub now wants a "personal access token" instead of a password. Direct them to https://github.com/settings/tokens to make one, then paste it where git asks for the password. This is more fiddly than `gh auth login` and it's worth gently encouraging them to install `gh` if they can.
- For making a new repo: they'll need to do the GitHub-website + `git remote add` dance described in "Push an existing folder to a brand-new GitHub repo".
- For PRs: they can open them on github.com after pushing their branch.

---

## A note on tone for the very first time

The very first time someone signs in to GitHub from a terminal, opens a PR, or pushes a project online — these are real *moments*. Don't rush past them. A short, genuine "you're signed in!" or "your first PR is up!" is worth a lot. They're going to remember today.
