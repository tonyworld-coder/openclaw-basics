# RUNBOOK - Test an OpenAI API Token and Push to GitHub

## 1. Purpose

Use this runbook to check an OpenAI API token and publish `RUNBOOK.md` to GitHub. A successful model-list response confirms authentication for the models endpoint at that time; it does not prove available credits or that paid requests will succeed.

## 2. What You Need

- Windows PowerShell.
- Git installed.
- A GitHub account with write access to `tonyworld-coder/openclaw-basics`.
- An OpenAI API token authorized for your use.
- The existing `openclaw-basics` folder on your computer.

Keep the real token out of files, commits, screenshots, and shared output. The commands below contain only `PASTE_TOKEN_HERE`. Entering a real token directly in a command can save it in shell history; use a private environment and follow your credential-handling policy. Revoke and replace any exposed token.

## 3. Step 1 - Test the API Token

Replace the placeholder privately, then run:

```powershell
curl https://api.openai.com/v1/models -H "Authorization: Bearer PASTE_TOKEN_HERE"
```

If Windows PowerShell resolves `curl` to an alias and rejects the arguments, use `curl.exe`:

```powershell
curl.exe https://api.openai.com/v1/models -H "Authorization: Bearer PASTE_TOKEN_HERE"
```

**Expected success:** a JSON model list. This shortened example is illustrative; these model IDs are not guaranteed to be available to your account:

```json
{
  "object": "list",
  "data": [
    { "id": "gpt-4", "object": "model" },
    { "id": "gpt-4o-mini", "object": "model" },
    { "id": "whisper-1", "object": "model" },
    { "id": "gpt-5", "object": "model" }
  ]
}
```

Read the response body, not just whether output appeared:

- **Model list:** the token authenticated for this endpoint. Credits and paid inference access still require separate checks.
- **Incorrect API key:** check for a wrong, mistyped, invalid, or revoked key. Obtain a valid token from the account owner.
- **Exceeded quota:** check credits, usage limits, and billing with the account owner. This does not necessarily mean the key expired; repeated retries do not restore credits.

## 4. Step 2 - Save and Push to GitHub

Create or update `RUNBOOK.md` inside your existing `openclaw-basics` folder. For this checkout, run:

```powershell
Set-Location "C:\Projects\Openclaw_Projects\openclaw-basics"
git status --short
git branch --show-current
git remote -v
git diff -- RUNBOOK.md
git diff --cached --name-only
```

Use your actual folder if it differs. Confirm the branch is `main` and `origin` points to `tonyworld-coder/openclaw-basics`. Stop if unrelated files are already staged; resolve their ownership before continuing. Check that the runbook contains no real token.

Stage only the runbook and review the staged changes:

```powershell
git add RUNBOOK.md
git diff --cached --name-only
git diff --cached -- RUNBOOK.md
git diff --cached --check
```

**Expected output:** the staged file list contains only `RUNBOOK.md`; the whitespace check reports no errors. If the content and scope are correct, run these commands one at a time:

```powershell
git commit -m "Add Runbook practice"
git push origin main
```

**Expected output:** the commit summary reports one file changed, and the push reports a successful `main -> main` update. Exact hashes and counts vary. Stop on an error and use the troubleshooting table rather than blindly repeating commands.

## 5. Step 3 - Verify on GitHub

Open the repository:

```text
https://github.com/tonyworld-coder/openclaw-basics
```

Select `main`, open `RUNBOOK.md`, and confirm the updated title and contents. Check the latest commit, then compare the local and remote commit IDs:

```powershell
git rev-parse HEAD
git ls-remote origin refs/heads/main
git status --short
```

The full hash from `git rev-parse HEAD` must match the hash beside `refs/heads/main`. Confirm that the same commit appears on GitHub. A clean working tree produces no output from `git status --short`; investigate remaining changes without deleting unrelated work.

## 6. Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Incorrect API key | Wrong, mistyped, invalid, or revoked token | Check the token privately and obtain a valid token from the account owner. Do not share it in support messages. |
| Exceeded quota | Exhausted credits, usage limit, or billing restriction | Check billing and limits with the account owner. Do not assume the key expired. |
| PowerShell rejects curl arguments | `curl` resolves to a PowerShell alias | Use the `curl.exe` command in Step 1. |
| Push fails with a network error | Connection or service interruption | Check connectivity, then inspect the remote commit before retrying an uncertain push. |
| Push fails with authentication or permission errors | GitHub sign-in or repository access problem | Check `git remote -v`, your GitHub authentication, and write access. An OpenAI token is not a GitHub credential. |
| Push rejected as non-fast-forward | Remote commits are not in your local branch | Run `git fetch origin`, review the differences, and integrate changes carefully or ask for help. Do not force-push or reset away work. |
| main versus master | Local and intended remote branch names differ | Check `git branch --show-current` and the GitHub branch. If the agreed branch is `master`, use `git push origin master` and verify `refs/heads/master`; do not blindly rename branches. |
| Nothing to commit | No new saved changes, or changes already committed | Save the file, check `git status` and recent commits, then verify the remote state. |

## 7. Final Checklist

- [ ] Token tested.
- [ ] File saved.
- [ ] Pushed.
- [ ] Verified on GitHub.

---

Last Updated 15 December 2026

Rollback: Run `git log --oneline -- RUNBOOK.md` to identify the unwanted RUNBOOK-only commit, then run `git revert <commit-hash>` and `git push origin main` to publish its reversal.
