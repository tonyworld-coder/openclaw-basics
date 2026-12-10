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

## 10. How I set up config and memory

I am Tony, and OpenClaw is already installed on my Windows computer. I inspect my existing setup instead of replacing it with a sample. [7][8]

### My small steps

1. I ask: "Inspect my active OpenClaw config with secrets hidden. Show the config path and workspace, but change nothing." In PowerShell, I can check:

   ```powershell
   openclaw config file
   openclaw config get agents.defaults.workspace
   ```

2. I keep settings and notes separate. My usual settings file is `C:/Users/TONY/.openclaw/openclaw.json`; the active path above takes priority. My workspace is `C:/Users/TONY/.openclaw/workspace`. Inside it, `MEMORY.md` holds durable facts and decisions, `USER.md` holds stable preferences, and `memory/YYYY-MM-DD.md` holds daily notes. [7][8]
3. If I need a setting changed, I ask: "Check the supported setting first. Explain the smallest change, preserve everything else, then apply only my approved change through OpenClaw settings and validate it." I can use `openclaw configure` for selected settings and `openclaw config validate` afterward. I ask for a read-back; I never paste a whole example over my config. [8][9]
4. I ask OpenClaw to read existing notes first, then create or merge my workspace `MEMORY.md` with my name and a short Day 1-3 learning summary. My current preferences belong in `USER.md`; a historical summary can mention what I learned about them. I also request a deliberately public-safe learning snapshot at `C:/Projects/Openclaw_Projects/openclaw-basics/MEMORY.md`.

**My repository snapshot is NOT active workspace memory and does NOT sync automatically.** I review it separately. I never blindly copy future private notes into my public repository.

### My memory test

I say: "Remember this harmless practice fact: my tutorial example plant is a sunflower. Save it in my workspace memory and read back the saved note." Then I start a fresh direct conversation and ask which plant I chose. If recall fails, I ask OpenClaw to inspect the saved note and memory-search status. A stale-index warning is not proof that the note was forgotten. I do not expect perfect recall. [7]

## 11. How I connect Google Drive safely

### My two sign-ins

1. I ask OpenClaw to verify that `@composio/googledrive` is installed and enabled, with MCP server `composio-googledrive`. If missing, I ask it to install the approved Composio plugin, with any required approval. I do not add a duplicate server. [10][12]
2. **First, I authorize MCP.** In my direct chat, I ask: "Connect my composio-googledrive MCP server and generate a fresh sign-in link." Alternatively, I open the installed plugin in Settings and choose its account Connect/Sign in action; the documented label is **Accounts → Sign in**. I complete the provider sign-in and consent, return to OpenClaw, and send another message. [10][11]
3. **Then, I connect my Google Drive account through Composio.** If the first real list attempt reports a missing account, I ask for Composio's fresh Google Drive connection link. I choose my intended Google account and review its consent screen. After I say "done," I ask OpenClaw to check that the connection is active, then actually list a few files. **Active does not mean sufficient access.** [12]

I never save sign-in links, codes, or tokens in this tutorial. An expired link means I request a new one. If the callback uses localhost, I complete it in the browser on my Gateway's Windows computer, not my phone. [11]

### If something fails

- **403 / insufficient scopes:** I reconnect the affected authorization layer and review the needed read/list permissions. I do not grant everything or write access just to list files. If the requested scope is absent or the error repeats, I stop and ask for auth-configuration inspection or support, not endless retries.
- **ENOTFOUND login.composio.dev:** I treat this as DNS/network trouble, not a permission error. I check normal browser internet and the hostname spelling from the error. Optionally, I run the read-only PowerShell check `Resolve-DnsName login.composio.dev`. I reconnect to my normal working internet and retry once. Persistent trouble needs provider/network/operator help, not unnecessary reauthorization, disabled firewall/TLS, or DNS configuration changes.
- **Successful empty list:** I know only that no files were visible to that request, not that my Drive is empty.

### My scoped practice

I ask: "In OpenClaw Test, show only files whose names start with Screenshot_. Preview moving only those files to From Telegram; ask if either folder is ambiguous." After reviewing, I authorize those moves. Moving needs intentional write access. I ask OpenClaw to verify both the source and destination afterward, leaving everything else alone.

### My safe publishing exercise

These are instructions, not a claim that I published. In my existing repository, I run:

```powershell
Set-Location 'C:/Projects/Openclaw_Projects/openclaw-basics'
git status
git diff --staged --name-only
git add -- TUTORIAL.md MEMORY.md
git diff --staged
git diff --staged --name-only
```

I stop if unrelated changes are staged. I review both files for secrets and private notes; only these two files should be staged. Then I run:

```powershell
git commit -m "Add config memory and Drive lessons"
git push
git status
```

I verify the commit on GitHub. I reuse my existing repository and remote: no new `git init`, new remote, or force-push. If a command fails, I stop.

### My references

- [7] Memory: `https://docs.openclaw.ai/concepts/memory`
- [8] Configuration: `https://docs.openclaw.ai/gateway/configuration`
- [9] Config CLI: `https://docs.openclaw.ai/cli/config`
- [10] MCP Settings: `https://docs.openclaw.ai/cli/mcp/control-ui`
- [11] OAuth: `https://docs.openclaw.ai/cli/mcp/transports`
- [12] Installed plugin `README.md` and `.mcp.json` in `C:/Users/TONY/.openclaw/extensions/composio-googledrive/`; installed Composio connection-tool documentation. I checked the matching local OpenClaw docs for these steps.
