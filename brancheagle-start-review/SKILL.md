---
name: brancheagle-start-review
description: Start a BranchEagle review and hand the user its link. Use when the user asks to review, walk through or "eagle" a GitHub PR or GitLab MR (link, owner/repo#N, group/project!N), or their local branch against main, with BranchEagle.
---

# Start a BranchEagle review

You start the review. The user does it. BranchEagle serves a guide on localhost, and the user works through it in the browser. You give no verdict and press nothing in the page. Only the user posts.

## 1. Pick the target

| The user asks for | Command |
| --- | --- |
| a PR or MR: a link, `owner/repo#N` or `group/project!N` | `brancheagle <ref> --repo <local clone>` |
| their current branch against main | `brancheagle --repo <repo>`: reviews `main...HEAD` (`master` when there is no `main`) |
| another branch or base | `brancheagle <base>...<branch> --repo <repo>` |

- **PR or MR:** `--repo` must be a clone of the PR's repository. Use the current directory when one of its remotes points at that repository (`git remote -v`). Otherwise ask the user where the clone is. Don't clone it yourself.
- **Local branch:** check that the branch is not main itself (`git rev-parse --abbrev-ref HEAD`). On main, ask which branch to review.
- A local range has no PR, so posting is disabled. The user can still read the guide and take notes. Say so when the user expects to post.

## 2. Only committed work is reviewed

For a local branch, run `git status --porcelain` in the repo before you start. If it prints anything, tell the user before you run the review:

> N files have uncommitted changes (list a few). The review covers committed work only, so they won't be in it. Commit them first, or start without them?

Wait for the answer. Don't commit, stash or reset for the user. If they commit, or say go ahead, start the review. BranchEagle repeats this warning on its own stderr when the head is the checked-out commit.

A PR or MR is reviewed at its pushed head, so local changes don't matter for it. Mention it only if the user seems to expect local commits that aren't pushed to be in it.

## 3. Start it

- Run the command as a **background process**: it keeps serving until it is stopped. Add `--no-open` only if the user doesn't want a browser tab. On macOS the page opens by itself.
- The run asks the user's agent (default `claude`) for the guide, through their own login, and that costs them money. Asking for a review covers this cost. Add `--no-llm` (rules and mechanical checks only) when the user asks for a quick or free run.
- Don't add `--ui` unless the user asks for screenshots. It installs and runs the reviewed code on this machine.
- Leave `brancheagle prepare`, `login` and `update` to the user.

Read the output until the guide is ready. The page's URL is printed on stdout (`http://127.0.0.1:<port>/…`), and stderr shows the steps and any `warning:` lines. Building the guide with a model takes a minute or more.

## 4. Hand over

Tell the user, in a few lines:

- the URL
- what is reviewed: the PR or MR, or `base...head` with the head's short sha
- every `warning:` line, word for word, uncommitted changes included
- that the review keeps running until they say stop, and that posting happens only when they press Post on the Finish page (for a PR or MR)

Then stop. Don't summarise the change, rate it or answer the guide's questions for the user unless they ask. When the user says they are done, stop the process you started.

## When it fails

If `brancheagle` is not installed, or the run exits with an error, quote the first error line. Then use the `brancheagle-troubleshoot` skill if it is installed, or run `brancheagle doctor --repo <repo>` and show its `fail` lines with their fixes.
