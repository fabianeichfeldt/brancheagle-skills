---
name: brancheagle-onboard-repo
description: Set up BranchEagle for a repository. Use when the user wants to onboard a repo to BranchEagle, write or revise .review/rules.json or .review/config.json, act on `brancheagle init` output, or got "No .review/rules.json on the base branch" for this repo.
---

# Onboard a repository to BranchEagle

BranchEagle guides a human through a pull request. Onboarding gives it the team's own risk rules (`.review/rules.json`) and, if wanted, settings (`.review/config.json`). The **user decides** every rule and setting: you propose, explain and ask. The work ends with files the user commits.

Run every command in the repository being onboarded. Call the installed `brancheagle`; `brancheagle --help` is the reference for flags.

## 1. Check the machine

Run `brancheagle doctor --repo . --json`. Each entry in `checks` has a `status` and, for `warn` and `fail`, a `fix`.

- A `fail` blocks the first run. Apply a fix yourself only when it stays inside this repository's `.review/` folder. For installs, sign-ins and files in the user's home, give the user the command to run.
- List the `warn` entries with what each one affects here.

Done when doctor reports `"ok": true`, or the user has seen each remaining `fail` and chosen to go on (an agent `fail` still allows `--no-llm` runs, but not step 2).

## 2. Get a proposal

`brancheagle init` makes one model call: it sends the repo's agent instructions, README, ADRs, test files and file tree, as of `HEAD`, to the user's selected agent. Say so and get a yes, then run `brancheagle init --repo .` (add `--agent <name>` if the user uses another agent than the default).

It writes `.review/rules.proposed.json`, which reviews ignore. It prints three lists: proposed review rules, proposed checks (invariants a test could decide), and invariants a test already holds. Done when you have read the file and any `dropped` lines in the output.

## 3. Walk through the rules, one at a time

If `.review/rules.json` exists, read it first and mark which proposals overlap.

For **each** proposed rule, show:

- what makes it fire (`paths`, `excludePaths`, `content`, `mode`), in plain words
- how much it would have matched: files under `paths` now (`git ls-files`), or commits touching them in recent history. A rule that fires on most changes buries the others.
- the line it cites in `source`: open that file and quote it
- `severity`, `category`, and the `reason` text the reviewer will read

Then ask: keep, change, or drop. Wait for the answer before the next rule. Ask in groups only if the user asks for that.

A `reason` describes what changed or asks the reviewer a question. Leave the verdict on the code to the reviewer.

Then show the proposed checks. An invariant that a test can decide belongs in a test or CI check; ask whether the user wants to write it later. It stays out of `rules.json` unless the user asks for it. Ask whether the team has risk areas the proposal missed.

Finish with a table of every proposal and its outcome (kept, changed, dropped, still open) and the count still open. Done when that count is zero.

## 4. Write the files

Write `.review/rules.json` with the kept rules only. Shape:

```json
{
  "version": 1,
  "rules": [
    {
      "id": "billing-changes",
      "paths": ["src/billing/**"],
      "excludePaths": ["src/billing/**/*.test.ts"],
      "category": "domain",
      "severity": "high",
      "reason": "How does this change affect rounding and currency conversion?",
      "source": { "file": "README.md", "line": 12 }
    },
    {
      "id": "legacy-price-formatting",
      "paths": ["src/**"],
      "content": "\\blegacyFormatPrice\\s*\\(",
      "mode": "ratchet",
      "category": "architecture",
      "severity": "medium",
      "reason": "Why does this change add a call to the legacy price formatter?"
    }
  ]
}
```

- Each rule needs a unique `id`, a `reason`, and `paths` or `content` (a JavaScript regex tested on added and removed lines; `ignoreCase` is optional).
- `category`: `security`, `architecture`, `safety-net`, `domain`, `operations`, `contract`, `data`, `concurrency`, `behaviour`, `other`.
- `severity`: `low`, `medium`, `high`. A rule can raise a change's risk, never lower it.
- `mode`: `flag` (default), or `ratchet`: fires only when the number of `content` matches in a file goes up.
- `"oneWay": true` marks a match as hard to undo.

`.review/config.json` is optional. Ask whether the user wants to change anything from the defaults (`brancheagle doctor --config` lists them); with no change, create no file. Shape:

```json
{
  "version": 1,
  "gates": { "high-risk-unreviewed": "block", "ci-failing": "warn" },
  "requirements": { "mcpTools": [], "referencePatterns": ["\\bshop#[0-9]+\\b"] }
}
```

- `gates` maps a gate id (the `gates.*` keys of `doctor --config`) to `off`, `warn` or `block`. A gate left out keeps its default. A repo `gates` object replaces every user's personal `gates` as a whole: tell the user.
- `requirements.referencePatterns`: regexes for ticket references. `requirements.mcpTools`: names of **read-only** MCP tools that may fetch tickets (needs the `claude` agent).
- `agent` and `ui` are per user and ignored in this file.

Unknown keys are ignored without an error, so keep to the keys above; `doctor` names any it ignores.

## 5. Confirm with a first review

Reviews read `rules.json` and `config.json` from the **base commit**, so the uncommitted files have no effect yet. Test them as personal files in a throwaway BranchEagle home, which leaves the user's real one untouched:

1. Create a directory with `mktemp -d`. Prefix every command in this step with `BRANCHEAGLE_HOME=<that directory>`. If `brancheagle --version` then prints another version than without the prefix, link the user's installed updates in: `ln -s ~/.brancheagle/app <that directory>/app`.
2. Run `brancheagle doctor --config --json --repo .`. In `layers`, take the `path` of `project-rules` and of `project-config`. Copy your `rules.json` and `config.json` to those paths.
3. Run it again. Both layers must show `"valid": true`, with no ignored-key warnings.
4. Pick a range that touches files a rule covers, for example `HEAD~10..HEAD`, and run `brancheagle <range> --repo . --no-llm --json > <that directory>/review.json`. No model runs.
5. In that JSON, `signals` with `"source": "repo-rule"` are rule hits; the personal copy shows as `repo-rule:personal:<id>`. Report each rule: how many hunks it hit, or that this range does not touch it. For a rule that should have hit and did not, fix it with the user and rerun. Check `warnings` too.
6. Remove the temporary directory.

Done when every written rule has a reported result.

## 6. Hand over

Stop here and leave the changes uncommitted. Tell the user:

- which files to commit: `.review/rules.json`, and `.review/config.json` if written. `rules.proposed.json` is a draft; ask whether to delete it.
- whether git ignores them: run `git check-ignore -v .review/rules.json .review/config.json` and show any matching ignore line.
- that the files take effect for changes whose base commit contains them, so only after they reach the target branch.
- what stays open: proposed checks to write as tests, remaining doctor warnings, and UI screenshots if the repo has a web UI (the `brancheagle-ui-recipe` skill).
