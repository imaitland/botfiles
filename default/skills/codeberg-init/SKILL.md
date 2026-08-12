---
name: codeberg-init
description: Use when the user wants to create a new repository on Codeberg and set it as the current repository remote origin.
---

## Skill Compatibility

This skill was migrated from a slash-command prompt. When invoked, treat any user text after the skill name as the command arguments. If the source text lists context with `!` command substitutions, gather that context explicitly with normal tool calls; those substitutions are not expanded automatically inside skills.

## Context

- Current directory: !`pwd`
- Current git remotes: !`git remote -v 2>/dev/null || echo "no remotes"`
- Current branch: !`git branch --show-current 2>/dev/null || echo "not a git repo"`

## Your task

Create a new repository on Codeberg and set it as the remote origin for this project.

### Steps

1. **Determine the repo name**: Use the argument "$ARGUMENTS" if provided, otherwise use the current directory name.

2. **Check for existing origin**: If an origin remote already exists, warn the user and ask before overwriting it.

3. **Check for Codeberg token**: The token should be in the environment variable `CODEBERG_TOKEN`. If not set, tell the user they need to set it:
   ```
   export CODEBERG_TOKEN=your_token_here
   ```
   They can create a token at https://codeberg.org/user/settings/applications

4. **Get the Codeberg username**: Run `curl -s -H "Authorization: token $CODEBERG_TOKEN" https://codeberg.org/api/v1/user` and extract the `login` field.

5. **Create the repo**: Use the Codeberg API (Gitea-compatible):
   ```
   curl -s -X POST https://codeberg.org/api/v1/user/repos \
     -H "Authorization: token $CODEBERG_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "REPO_NAME", "auto_init": false, "private": true}'
   ```
   Check the response for errors. If the repo already exists, ask the user if they want to use the existing one.

6. **Add the remote**: Add the Codeberg repo as origin using SSH:
   ```
   git remote add origin git@codeberg.org:USERNAME/REPO_NAME.git
   ```

7. **Generate sanitized templates for files containing secrets**: Before committing or pushing, scan all files about to be committed for likely secrets — API tokens, passwords, private keys, credentials, etc. For each file that contains secrets:

   - **JSON config files** (e.g. `settings.json`): Create a `<filename>.template` alongside it. Copy the full structure but replace secret values with descriptive placeholders like `"<your-codeberg-token>"`. Preserve all non-secret keys and values exactly. Add the real file to `.gitignore` and commit the template instead.

   - **`.env` files**: Create a `.env.example` alongside it. Keep all key names but replace secret values with placeholders like `your_token_here`. Add the real `.env` to `.gitignore` and commit the `.env.example` instead.

   - **Other files with embedded secrets**: Create a `<filename>.example` with placeholders. Same pattern — gitignore the real file, commit the example.

   **What counts as a secret**: Any value whose key/name contains `token`, `secret`, `password`, `key`, `credential`, `auth`, `api_key`, or similar. When in doubt, treat it as a secret.

   **Keeping templates in sync**: If template/example files already exist in the repo, update them to reflect the current structure of the real file — add any new keys (with placeholders for secrets, real values for non-secrets) and remove keys that no longer exist. Never overwrite a placeholder with a real secret. Show the user a diff of what changed in the templates.

8. **Push**: Push the current branch with `-u` to set upstream tracking:
   ```
   git push -u origin BRANCH_NAME
   ```

9. **Confirm**: Show the user the repo URL: `https://codeberg.org/USERNAME/REPO_NAME`
