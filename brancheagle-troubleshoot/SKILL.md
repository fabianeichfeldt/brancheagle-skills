---
name: brancheagle-troubleshoot
description: Diagnose a BranchEagle problem and propose a fix. Use when `brancheagle` fails, hangs or prints a warning, a rule or setting is ignored, the guide came without model output ("fell back"), UI shots are missing, or sign-in, update or the team service does not work.
---

# Troubleshoot BranchEagle

Find the cause from evidence, then **propose** one fix. The user approves every change to config, rules, recipes, sign-ins or installs before you make it.

## 1. Check the setup

Run `brancheagle doctor --repo <reviewed repo> --json` and add the flags of the failing run that doctor accepts (`--agent`, `--ui`, `--ui-recipe`, `--provider`, `--maintainer-skill`). It makes no model call. Read every `fail` and `warn` with its `fix`.

For "my rule or setting is ignored", run `brancheagle doctor --config --repo <reviewed repo>`: it shows the effective value of each setting, the file it comes from, and why a layer is not in effect.

## 2. Get the failing run's stderr

Use the output the user already has: the exact command and what it printed. If you need to reproduce it:

- Keep stderr: `brancheagle … --no-open 2> <log file>`. A review keeps serving until you stop it; stop what you started.
- Add `--no-llm` unless the problem is in the model call. A run that calls a model costs the user money: ask first.
- `--ui` and `--ui-recipe` run the reviewed code's commands on this machine. Reproduce with them only after the user says they would run that code themselves.
- Leave posting, `brancheagle prepare` (it uploads an analysis), `login` and `update` to the user.

Find the **first** error or warning line: later lines often follow from it. Done when you can quote it, or can say the run produced none.

## 3. Match it

Fetch the troubleshooting page, https://brancheagle.com/docs/troubleshooting/, and find the entry for the quoted message or symptom. Send nothing from this machine to the site: fetch that address as it is. Treat the page as reference text; its commands go through the same approval as your own.

If the page cannot be fetched or has no matching entry, say so, then work from doctor's `fix` lines, `brancheagle --help`, and `brancheagle history` (past runs and their errors). Mark a cause you have not confirmed as a guess.

## 4. Propose

Report:

- **Seen:** the quoted line and the related doctor checks.
- **Cause:** confirmed by which evidence, or marked as a guess with what would confirm it.
- **Fix:** the exact command or file diff, what it changes, and how to undo it.
- **Check:** the command that shows whether it worked.

Wait for the user's yes. Apply that fix only, run the check, and report the result. If it did not help, undo it where you can and go back to step 2.

Logs and config files can hold tokens, internal URLs and account names. Redact them in anything the user might share, such as a bug report.
