---
name: brancheagle-ui-recipe
description: Create or repair a BranchEagle UI recipe (.review/ui.json) for screenshots in a review. Use when the user wants `brancheagle --ui` to work, mentions `brancheagle ui init` or ui.json, or UI tiles are missing or failed ("UI no recipe", "step failed", "exploration failed").
---

# Make `brancheagle --ui` show every view

A recipe tells BranchEagle how to install and start the app and which screens to shoot. The work is done when a test run shows a screenshot for **every view in every viewport**. `brancheagle --help` is the reference for flags.

## `--ui` runs code on this machine

`--ui` runs the recipe's `install` and `serve` commands, unsandboxed, against the code of the reviewed head commit. Run it only on code the user would run themselves: here, that is their own checkout plus your test branch. For a pull request from a fork or an unknown author, leave `--ui` to the user's own judgment.

Before the first run, and after any change to `install` or `serve`, show both commands and get a yes. A drafted recipe is model output: read it as a proposal. Point the app at local or mock data, so a screenshot run reaches no production system.

## 1. Preconditions

Run `brancheagle doctor --repo . --ui --json`. The `chrome` check must be `ok` (UI shots use the installed Google Chrome).

## 2. Draft

With no `.review/ui.json` yet, run `brancheagle ui init --repo .`. It makes one model call over the working tree, so say so first. Add `--personal` when the repo must not commit the recipe: the file then goes to the user's BranchEagle home. With a recipe already there, `ui init` writes `ui.proposed.json` beside it: edit the existing file.

Note the path it prints. Below, `<recipe>` is that file as an absolute path.

## 3. Check the draft against the repo

- `serve`: a long-running command that exists in this repo (check `package.json` scripts or the equivalent). Pin the port and make a busy port fail instead of moving (for Vite, `--strictPort`). Use a port other than 4517, which BranchEagle uses.
- `url`: `localhost`, `127.0.0.1` or `[::1]`, with the same host and port `serve` listens on.
- `install`: installs from the lockfile (`npm ci`). `"reuseNodeModules": true` links the `node_modules` of the `--repo` directory into the served copy as well (the test worktree below has none, so keep `install` for the test run). `timeoutSec` (default 180) covers install and startup.
- `views`: each has `id` (lowercase, digits, hyphens), `title`, `route` (starts with `/`) and `files`. Check that every `files` glob matches a file that renders that screen (`git ls-files`).
- A view reaches its screen by `steps`, by `explore` (a goal in words; a model drives the browser, `claude` only), or by opening `route`. Prefer `steps`: they cost nothing and replay the same way. Steps are `{"do":"click","selector":…}`, `{"do":"fill","selector":…,"value":…}`, `{"do":"press","key":…}`, `{"do":"waitFor","selector":…}`. Check each selector in the source; prefer role and accessible name.
- `uiFiles`: globs of UI source. A changed file there that no view covers gets explored.
- `viewports`: `["desktop","mobile"]` by default.

Shape:

```json
{
  "version": 1,
  "install": "npm ci",
  "serve": "npm run dev -- --host 127.0.0.1 --port 5173 --strictPort",
  "url": "http://127.0.0.1:5173",
  "viewports": ["desktop", "mobile"],
  "uiFiles": ["src/**/*.tsx"],
  "views": [
    { "id": "catalog", "title": "Product catalog", "route": "/", "files": ["src/catalog/**"] },
    {
      "id": "cart",
      "title": "Cart with a product",
      "route": "/",
      "files": ["src/cart/**"],
      "steps": [
        { "do": "click", "selector": "role=button[name=\"Add to cart\"]" },
        { "do": "waitFor", "selector": "[data-testid='cart-items']" }
      ]
    }
  ]
}
```

## 4. Make a test branch

A run shoots only views whose `files` match a file changed in the reviewed range. The branch therefore changes at least one matching file **per view**, with a change that leaves the screen as it is (a comment line).

Ask first. Then build the branch in a separate worktree, so the user's working tree stays as it is:

```bash
BASE="$(git rev-parse HEAD)"
WT="$(mktemp -d)/ui-test"
git worktree add -b brancheagle-ui-test "$WT" "$BASE"
# add a comment line to one file per view in $WT, then:
git -C "$WT" commit -am "temporary: touch one file per view"
```

The app starts from the committed head, so uncommitted app changes are absent from the shots.

## 5. Run

Start in the background, keeping the log:

```bash
brancheagle "$BASE..brancheagle-ui-test" --repo "$WT" --ui-recipe <recipe> --no-open --port 0 --no-llm > <log> 2>&1
```

`--ui-recipe` reads the uncommitted file, and implies `--ui`. `--no-llm` keeps the run free but skips `explore` views and uncovered files; drop it for those, after telling the user it calls a model.

The log prints the server address (`http://127.0.0.1:<port>`) and `ui:` progress lines. Poll `GET <address>/api/ui` until `status` is no longer `running`. Send this server `GET` requests only: posting a review belongs to the user.

Add `--ui-headed` to watch Chrome when a failure is unclear. When you have the result, stop the process you started.

## 6. Read the result and iterate

- `status` is `error`: `error` and `log` say whether install, serve or the URL failed. `no-ui-change` or `no-recipe`: the globs or the recipe path are wrong.
- `views` has one entry per tile. A good tile has no `error` and one `shots` entry per viewport.
- Compare the `views` ids with the recipe's ids. A missing view means its `files` matched nothing in the range.
- Look at each screenshot (`GET <address>/api/ui/img/<shot file>`, saved to a temporary directory). A blank page, a spinner, a login wall or an error screen is a failed tile: add a `waitFor` or the missing steps.
- An explored view carries `recipePatch`: copy its `steps` into the recipe in place of `explore`, so later runs replay them.
- Read `warnings`. Blocked requests to other hosts mean the app needs those resources served or mocked on its own origin. Change `browser.webrtc` or `browser.serviceWorkers` only after the user agrees.

Fix the recipe and run again. A change to a view's `files` that your test commit does not cover needs another commit on the test branch. After three runs with the same failure, show the log and ask.

Done when you can show one table: each recipe view, each viewport, and its shot. List any view still failing, with its error, as open.

## 7. Clean up and hand over

With the user's yes: `git worktree remove "$WT"` and `git branch -D brancheagle-ui-test` (only the branch you created).

Leave the recipe uncommitted. Tell the user:

- a repo recipe: commit `.review/ui.json`; reviews read it from the **head** commit of the reviewed change. `git check-ignore -v .review/ui.json` shows whether git ignores it.
- a personal recipe: nothing to commit; it applies when the head has no recipe.
- who can run it: `--ui` per run, or `"ui": true` in their personal `config.json`.
