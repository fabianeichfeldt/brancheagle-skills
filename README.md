# BranchEagle skills

Agent skills for [BranchEagle](https://brancheagle.com), a tool that guides a human reviewer through a pull or merge request. These skills help an agent such as Claude Code set the tool up, start a review and fix problems. They are instructions only: they call the `brancheagle` command you have installed, and contain no part of BranchEagle itself. You need BranchEagle to use them.

| Skill | Use it to |
| --- | --- |
| [brancheagle-onboard-repo](brancheagle-onboard-repo/SKILL.md) | set up a repository: check the machine, go through the proposed risk rules one by one, write `.review/rules.json` and `.review/config.json`, and try them before you commit |
| [brancheagle-start-review](brancheagle-start-review/SKILL.md) | start a review of a PR or MR, or of your branch against main, and get the link. Only committed work is reviewed; it warns about uncommitted changes first |
| [brancheagle-ui-recipe](brancheagle-ui-recipe/SKILL.md) | get UI screenshots working: write `.review/ui.json` and run it on a test branch until every view has a screenshot |
| [brancheagle-troubleshoot](brancheagle-troubleshoot/SKILL.md) | go from `brancheagle doctor` and the error output to a proposed fix |

In each one you decide: the skills ask before they change settings, and they leave committing to you. `brancheagle-ui-recipe` runs your app's install and start commands on your machine, so use it only on code you would run yourself.

## Install

With a BranchEagle version that bundles them:

```bash
brancheagle skills install          # into ~/.claude/skills/
brancheagle skills list             # what is installed, and in which state
```

- `--dir <path>` installs somewhere else, for example a project's `.claude/skills/`.
- Run `install` again after a BranchEagle update. It updates the skills you have not edited. A skill you changed, or one it did not install, is skipped with the reason.
- `--force` replaces skipped skills with the bundled version and discards your edits to the bundled files. Files you added stay. Symlinks are left alone.

Without the command, copy a skill's folder into `~/.claude/skills/`. `brancheagle skills install` then treats a copy you have not edited as its own.

## Maintainer review: bring your own skill

BranchEagle's optional maintainer review runs a skill **you** provide. None is included here. By default it reads `~/.claude/skills/maintainer-review/SKILL.md`; `--maintainer-skill <path>` or `BRANCHEAGLE_MAINTAINER_SKILL` point elsewhere.

## License

MIT, see [LICENSE](LICENSE). The license covers these skill files. BranchEagle has its own license.

This repository is a mirror: changes are made upstream and copied here.
