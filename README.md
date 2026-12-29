# dot-claude: an AI-assisted delivery workflow for Claude Code

These are the Claude Code skills I use to take a ticket from Linear to a merged, released
change. Claude does the legwork at each step: analysis, planning, building with separate
reviewer agents, review triage, emulator testing and release notes. **A human signs off at
every gate.** Nothing moves to the next step, gets pushed, or gets marked ready for review
without my explicit go-ahead.

For the full flow with a diagram, see [docs/workflow.md](docs/workflow.md).

## The skills

| Skill | What it does |
|---|---|
| [`ticket-flow`](skills/ticket-flow/SKILL.md) | The per-ticket checklist: Linear analysis → plan → phased build → expert review → draft PR → CodeRabbit → hooks audit → comment check → manual run → Android UAT. Keeps a state file per ticket, so parallel sessions can resume and report status. |
| [`finalize-for-pr`](skills/finalize-for-pr/SKILL.md) | The pre-PR gate. Runs four agents in parallel (CodeRabbit triage, test-gap audit, comment check, and a check against *my own* recurring review feedback), then merges them into one numbered checklist. |
| [`comment-check`](skills/comment-check/SKILL.md) | Finds comments that are wrong, stale, or narrating history. This is the one failure no test and no CI job catches. It also sweeps comments *outside* the diff that the diff made false. |
| [`hooks-audit`](skills/hooks-audit/SKILL.md) | Flutter only. Flags business logic in widgets that belongs in `use_*.dart` hooks, proposes where each piece moves, and applies the moves I approve. |
| [`create-release`](skills/create-release/SKILL.md) | Writes plain-language Google Play "What's new" notes from merged PRs and Linear tickets, bumps the version, opens the PR, merges on green CI, then watches `main` and alerts me. |

### The personal feedback reference

`finalize-for-pr` checks each diff against a list of things human reviewers have
repeatedly asked me to fix. I built mine from 23 reviewed PRs (149 inline comments, 30
review bodies), which gave 14 themes. The top theme, "a test for every new branch", came
up in 10 of the 23.

That file quotes real coworkers, so it is **not** in this repo. Instead:

- [`REFERENCE.example.md`](skills/finalize-for-pr/REFERENCE.example.md) shows the format,
  with made-up data.
- `/finalize-for-pr build-reference` builds *your* reference from *your* GitHub PR history,
  saved as `REFERENCE.local.md`. It is git-ignored.

## Install

**As a plugin** (recommended):

```
/plugin marketplace add PhysicalRevelry/dot-claude
/plugin install delivery-workflow@physicalrevelry-dot-claude
```

**Or by symlink**, if you want to edit the skills and keep their short names:

```sh
git clone https://github.com/PhysicalRevelry/dot-claude ~/projects/dot-claude
for s in ~/projects/dot-claude/skills/*; do ln -s "$s" ~/.claude/skills/; done
```

### Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`), signed in.
- A Linear connector in Claude Code (for `ticket-flow` and `create-release`).
- [CodeRabbit](https://coderabbit.ai/) on the repo, for the PR review steps.
- `ticket-flow` also uses two commands based on
  [savaki/dot-claude](https://github.com/savaki/dot-claude). See
  [overlays/README.md](overlays/README.md) to set them up.
- Android SDK and an emulator, for `ticket-flow` step 9.

## Design rules that run through every skill

- **Explicit invocation only.** No skill runs on its own initiative.
- **Gates, not momentum.** Every step ends with a summary that includes "Deviations from
  plan", and then waits for a yes.
- **Delegated reviews are never substituted.** If a step names an agent, a skill, or a
  bot, that exact thing produces the output. The orchestrating session never writes the
  review itself.
- **Reports stay local.** HTML reports are written outside the repo, so they cannot be
  committed by accident, and they are never published.
- **"No findings" and "didn't run" look different.** A skipped check is reported as
  skipped, never left out of the report where it would read as clean.

## Contributing to this repo

Enable the pre-commit guard once per clone:

```sh
git config core.hooksPath .githooks
```

It blocks staging a `REFERENCE.local.md`. It also blocks any words listed in
`.githooks/blocked-words.local`, a git-ignored file with one regex per line, so names you
must never publish stay out of commits and out of the repo.

## License

MIT, for my work. The savaki commands are credited in [NOTICE](NOTICE) and are not
included.
