# Runbook - Learning Practice

## My Goal

My goal was to test the OpenAI API token that Prof renewed and practice pushing my work to GitHub. This is my learning record, not a deployment guide.

## Prerequisites

For this practice, I needed:

- Windows PowerShell.
- Git.
- A GitHub account with access to my repository.
- The OpenAI API token from Prof, kept private.

## Step 1: Test My OpenAI API Token

This is the command I recorded, with the real token replaced by a placeholder:

```powershell
curl https://api.openai.com/v1/models -H "Authorization: Bearer PASTE_TOKEN_HERE"
```

If Windows PowerShell treats `curl` as an alias and rejects these arguments, I can use `curl.exe` instead:

```powershell
curl.exe https://api.openai.com/v1/models -H "Authorization: Bearer PASTE_TOKEN_HERE"
```

The command returned a long list of models, including `gpt-4`, `gpt-4o-mini`, `gpt-5`, `whisper-1`, and `gpt-realtime`. I used the same old token that Prof renewed, not a newly issued token. This describes my original practice test, not a new test during this rewrite.

A successful model-list response shows that authentication worked for that endpoint at the time. It does not prove that I have credits or permission for every model or that a paid inference request will succeed.

**Token safety:** I keep the real token out of this file, Git commits, screenshots, and shared terminal output. Replacing the placeholder directly in a terminal command can leave the token in shell history. If a real token is exposed, I ask Prof to revoke and replace it rather than just deleting it from the document.

## Step 2: Save My Work and Push to GitHub

During my original practice, I created `RUNBOOK.md` in this folder:

```text
C:\Users\HP\Documents\Openclaw_Projects\openclaw-basics
```

This was my original practice location. That HP folder was not present on the machine used for this rewrite.

The existing checkout verified for this rewrite is:

```powershell
Set-Location "C:\Projects\Openclaw_Projects\openclaw-basics"
```

Before publishing, I check the repository, branch, changes, and staged files:

```powershell
git status --short
git branch --show-current
git remote -v
git diff -- RUNBOOK.md
git diff --cached --name-only
```

These are the Git commands from my practice:

```powershell
git add RUNBOOK.md
git commit -m "Add Runbook practice"
git push origin main
```

I run them one at a time. After `git add RUNBOOK.md` and before committing, I review:

```powershell
git diff --cached --name-only
git diff --cached -- RUNBOOK.md
```

I proceed only when the staged changes contain `RUNBOOK.md` alone and no secrets. If another file is staged, I stop and resolve that separately rather than include someone else's work.

## Step 3: Verify My Work on GitHub

After a successful push, I open my repository:

```text
https://github.com/tonyworld-coder/openclaw-basics
```

I select the branch I pushed, open `RUNBOOK.md`, and check that the title is **Runbook - Learning Practice** and the updated content is visible. I also check the latest commit so I do not mistake an older version for the new one.

## Troubleshooting

### Incorrect API key

An incorrect-key error means I should check for a wrong, mistyped, invalid, or revoked key. I check that I used the token Prof intended and that I did not leave `PASTE_TOKEN_HERE` in the command. I never paste the real token into a chat or issue when asking for help.

### Exceeded quota

A quota error can mean exhausted credits or a billing, budget, or usage limit. It does **not** necessarily mean the token expired. I read the error message and code, then ask Prof or the account owner to check billing and limits. Repeating the same request does not fix exhausted credits.

### PowerShell rejects the curl command

I try the `curl.exe` version shown in Step 1 if the `curl` alias is interfering. I read the response body for an API error rather than treating any terminal output as success.

### Git push fails

I read the full error and check:

```powershell
git status
git branch --show-current
git remote -v
```

- For a network error, I check my connection.
- For an authentication or permission error, I check my GitHub sign-in and repository access. The OpenAI token is not a GitHub credential.
- For a non-fast-forward rejection, I fetch the remote changes with `git fetch origin`, review what changed, and ask for help integrating the work if needed. I do not force-push or reset away work.
- If Git says there is nothing to commit, I check whether the intended changes are already committed before retrying.

### main versus master

The verified checkout uses `main`, which matches my recorded `git push origin main` command. In another checkout, I first check the current branch and the intended GitHub branch. If the agreed branch is `master`, I use `git push origin master` instead. I do not blindly rename branches or force a push to make an error disappear.

## What I Learned

- I can use `curl` to send an API request and inspect its response.
- A model list and an error response mean different things; authentication success is not a guarantee of available credits or paid inference access.
- `git add` stages the changes I choose.
- `git commit` records staged changes locally.
- `git push` sends local commits to the remote repository.
- I should review exactly what I am publishing and verify the result on GitHub.
- I must keep API tokens private.

## Technical References

I used the official OpenAI documentation to distinguish authentication errors from quota errors and understand the model-list endpoint:

- Error codes: `https://developers.openai.com/api/docs/guides/error-codes`
- List models: `https://developers.openai.com/api/reference/resources/models/methods/list`
