# Overlays: my additions to savaki's commands

`ticket-flow` runs two commands that started as
[savaki/dot-claude](https://github.com/savaki/dot-claude)'s `phased-build.md` and
`expert-review.md`. That repo has no license, so its files are not copied here. This
folder holds only what I added to them:

| File | What it adds |
|---|---|
| `phased-build-local.additions.md` | A Writing Style section (explanations written for a tech manager) and an HTML plan report saved outside the repo |
| `expert-review-local.additions.md` | The same Writing Style section |

## Build the local commands

1. Get the base commands:

   ```sh
   git clone https://github.com/savaki/dot-claude ~/projects/savaki-dot-claude
   cp ~/projects/savaki-dot-claude/commands/phased-build.md  ~/.claude/commands/phased-build-local.md
   cp ~/projects/savaki-dot-claude/commands/expert-review.md ~/.claude/commands/expert-review-local.md
   ```

2. Open each `*.additions.md` file here and paste each numbered section into the matching
   `-local.md` file at the place its heading names.

3. Check that `/phased-build-local` and `/expert-review-local` show up in Claude Code.
