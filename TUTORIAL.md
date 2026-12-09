# Git basics: from your folder to GitHub

Run these commands yourself in PowerShell, one step at a time. Stop if a command fails; do not continue blindly. This lesson does not assume that GitHub authentication or a remote repository already exists.

## 1. Four places to understand

- **Working folder:** the files you open, edit, and save.
- **Staging area:** the exact changes you select for your next snapshot. `git add` copies the current version here. If you edit again, stage again.
- **Local history:** snapshots called commits, stored by Git on your computer. A commit is not an upload.
- **GitHub:** a separate online service that can hold a remote copy of your repository. `push` sends commits there.

Think: edit → stage → commit locally → push to GitHub. Git works locally even without GitHub. [1][2]

## 2. The six commands

| Command | Plain meaning | Example |
| --- | --- | --- |
| `git init` | Start Git tracking for a folder. | `git init -b main` |
| `git add` | Select current file contents for the next commit. | `git add README.md` |
| `git commit` | Save the staged snapshot in local history. | `git commit -m "Describe my change"` |
| `git push` | Send local commits to a remote. | `git push -u origin main` |
| `git pull` | Fetch remote work and integrate it locally. | `git pull --ff-only` |
| `git status` | Show staged, unstaged, and untracked files. | `git status` |

`origin` is a nickname for a remote; `main` is the branch used in this lesson. A branch is a named line of commits. [1][2][3][4]

## 3. Open the right folder

```powershell
Set-Location 'C:/Projects/Openclaw_Projects/openclaw-basics'
Get-Location
Get-ChildItem -Force
git --version
git rev-parse --show-toplevel
```

Before initialization, the last command should report that this is not a Git repository. That is expected. If it instead prints this folder, Git is already initialized: skip initialization. If it prints a parent folder, stop and ask for help so you do not accidentally work in another repository. If `git --version` fails, install Git for Windows before continuing.

## 4. Initialize once

Only for a folder not already in a Git repository, run this **once**:

```powershell
git init -b main
git status
```

This creates local Git metadata in `.git` and starts the branch named `main`; it does not create a GitHub repository. Do not delete or edit `.git` by hand. You do not run `init` for every change. [2][3]

### Check commit identity before your first commit

```powershell
git config --get user.name
git config --get user.email
```

If a value is present, keep it unless you deliberately intend to change it. Only if a value is missing, run its corresponding line below after replacing the placeholder:

```powershell
git config --local user.name "YOUR NAME"
git config --local user.email "YOUR COMMIT EMAIL"
```

Do not use the literal placeholder text. `--local` limits this setting to this repository. Commit identity is attribution, not a GitHub login. Your commit email becomes part of history; choose an appropriate email, or copy your GitHub-provided no-reply address from your account settings if you prefer privacy. [5]

## 5. Stage, inspect, and commit

```powershell
git add README.md TUTORIAL.md .gitignore
git diff --staged
git status
```

Review what will be recorded. If the diff opens a scrolling viewer, press `q` to leave it. Check for secrets and unintended changes. If you change a file after staging, run `git add` for that file again. When the staged contents are correct:

```powershell
git commit -m "Add Git basics tutorial"
git status
```

A clean working tree means there are no pending tracked changes (and no reported untracked files). It does not prove that anything was uploaded. If other files exist, they may still appear as untracked; do not add them blindly. [1][2]

## 6. Create your GitHub repository and publish

1. Sign in to your own GitHub account and create a repository named `openclaw-basics`.
2. Choose **Public** if anyone may view the contents, or **Private** to restrict access. Neither is a safe place for passwords or private keys.
3. Create an **empty repository**: do not auto-add a README, `.gitignore`, or license. You already have local files; extra remote commits complicate this first push.
4. Copy that repository's HTTPS URL. [3]

First inspect existing remotes:

```powershell
git remote -v
```

Only if `origin` does not exist, use the following example after replacing **YOUR-USERNAME** with your actual GitHub username. This is a placeholder URL, not a verified repository:

```powershell
git remote add origin https://github.com/YOUR-USERNAME/openclaw-basics.git
git remote -v
git push -u origin main
```

If `origin` already exists, inspect its URL. Continue only if it is your intended repository; otherwise stop and ask for help rather than overwriting it. `-u` remembers the remote branch so future `git push` and `git pull` can use it. After a successful push, refresh your GitHub repository page and check the files and commit. [1][3]

If prompted, complete authentication through your trusted Git/GitHub sign-in flow. Your commit name and email do not authenticate you. Never paste tokens, passwords, private keys, or login codes into chat, files, commit messages, or a remote URL. If authentication fails, share only the error text with secrets removed.

## 7. The next change

After the first successful push, begin with a clean working tree:

```powershell
git status
git pull --ff-only
```

If status shows unfinished edits, finish and commit your intended work before pulling. `pull --ff-only` fetches remote changes and updates your branch only when it can move forward without combining divergent histories. If both sides have different new commits, it stops safely rather than creating a merge. Stop and ask for help; do not force-push or delete work to get past the error. [4]

Edit and save a file, then:

```powershell
git add README.md
git diff --staged
git commit -m "Explain what I learned"
git push
git status
```

If push is rejected because the remote has new commits, do not force-push. Try `git pull --ff-only` with a clean working tree; if it reports divergence, stop and ask for help. [4]

## 8. Small practice exercise

1. After publishing, run the status and pull commands above.
2. Open `README.md` in your editor. Add a section called `What I learned` and one sentence explaining why commit is different from push. Save it.
3. Run `git status`: notice the modified file.
4. Run `git add README.md`, then `git diff --staged`: check your sentence.
5. Run `git commit -m "Record my first Git lesson"`.
6. Run `git push`, then refresh GitHub and find your sentence.

## 9. What .gitignore does

`.gitignore` lists files that should stay untracked, such as logs, editor clutter, environment secrets, and private keys. This project's rules leave `.env.example` eligible to be tracked, but that example must contain only dummy values. Markdown documents and `.gitignore` itself remain eligible too.

Adding a pattern does **not** remove a file already tracked or erase it from past commits. Ignoring is not a security guarantee: always review staged changes. If a real secret has been committed, stop and get help revoking/rotating it and cleaning the history; simply deleting the file is not enough. [3][6]

## Official references

Checked against official documentation. Reference URLs are shown as text so you can copy them into your browser.

- [1] Git cheat sheet: `https://git-scm.com/cheat-sheet`
- [2] Git tutorial: `https://git-scm.com/docs/gittutorial`
- [3] GitHub: adding locally hosted code: `https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github`
- [4] Git pull: `https://git-scm.com/docs/git-pull`
- [5] Git configuration: `https://git-scm.com/docs/git-config`
- [6] Git ignore rules: `https://git-scm.com/docs/gitignore`

## What I learned

Commit saves my work locally on my own computer, while push sends those saved commits to GitHub so others can see them.
