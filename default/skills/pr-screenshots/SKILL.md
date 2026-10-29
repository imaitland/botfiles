---
name: pr-screenshots
description: Use when opening or updating a GitHub pull request that changes UI or rendered HTML — capture light, dark and phone-width screenshots with headless Chrome and attach them through an orphan `screenshots` branch.
---

# Screenshots in UI pull requests

Every pull request with a UI change carries screenshots of it in its description: before and after,
or after alone for new UI. A pull request with no UI change says so.

## Capture

Headless Chrome, one fresh profile per shot (a shared one reuses a running browser and drops the
scale factor to 1x):

```sh
chrome=/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome
"$chrome" --headless --user-data-dir="$(mktemp -d)" --force-device-scale-factor=2 \
  --blink-settings=preferredColorScheme=1 --window-size=1280,900 \
  --screenshot=light.png "file:///path/or/http://localhost:5173/"
```

- Light: `preferredColorScheme=1`. Dark: `preferredColorScheme=0`.
- Phone width: the window won't go narrow enough, so screenshot a small page holding the target in an
  `<iframe>` 390px wide.
- Use the repository's own examples. The images will be as public as the repository: never private
  data, client data or credentials.

## Attach

`gh` can't upload images, so commit them to the repository:

1. On an orphan branch `screenshots` (create it once: `git switch --orphan screenshots` in a worktree),
   put the images in `pr-<n>/`, commit (signed, like any commit) and push.
2. Link each by the raw URL pinned to that commit's sha, so the link survives later pushes:
   `https://raw.githubusercontent.com/<owner>/<repo>/<sha>/pr-<n>/light.png`.
3. Edit the description with the API: `gh pr edit` can fail on a GraphQL error about Projects
   (classic). Write the body to a file, then
   `gh api -X PATCH repos/<owner>/<repo>/pulls/<n> -F body=@body.md`.

When briefing a subagent or cloud agent that will open a UI pull request, pass this rule on.
