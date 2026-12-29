# expert-review-local add-ons

My additions to `expert-review.md` from [savaki/dot-claude](https://github.com/savaki/dot-claude).
The base command is savaki's work and is not copied here. See `overlays/README.md` for how
to combine the two into `~/.claude/commands/expert-review-local.md`.

## 1. Frontmatter description (replace the `description:` line)

```markdown
description: Three-expert code review (Architect, Security, Product Owner) — local copy, explanations written for a tech manager
```

## 2. Writing Style (append at the end of the file)

```markdown
## Writing Style

Write every explanation as though a tech manager will read it — someone technical enough to follow the reasoning, but not familiar with this code.

- **Set the scene first.** Before stating a finding, explain the situational context: what this part of the code does, when it runs, and who or what depends on it. The reader should understand why the finding matters before reading what's wrong.
- **Use plain language.** Prefer everyday words over jargon. When a technical term is necessary, briefly explain it the first time it appears.
- **State the consequence.** Say what actually happens to users, data, or the team if the issue is left alone.
```
