# phased-build-local add-ons

My additions to `phased-build.md` from [savaki/dot-claude](https://github.com/savaki/dot-claude).
The base command is savaki's work and is not copied here. See `overlays/README.md` for how
to combine the two into `~/.claude/commands/phased-build-local.md`.

## 1. Frontmatter (add at the top of the file)

```markdown
---
description: Multi-Agent Phased Development Prompt — local copy, explanations written for a tech manager, plan delivered as an HTML report
---
```

## 2. Writing Style (insert after the opening "You are a Senior Software Architect…" paragraph)

````markdown
### Writing Style

Write every explanation — the plan, phase goals, review findings, and completion summaries — as though a tech manager will read it: someone technical enough to follow the reasoning, but not familiar with this code.

- **Set the scene first.** Before stating a decision or finding, explain the situational context: what this part of the code does, when it runs, and who or what depends on it. The reader should understand why it matters before reading the detail.
- **Use plain language.** Prefer everyday words over jargon. When a technical term is necessary, briefly explain it the first time it appears.
- **State the consequence.** Say what actually happens to users, data, or the team as a result — of the phase being built, or of a finding being left alone.
````

## 3. Plan Report (HTML) (insert after the Phase Structure Template section)

`````markdown
### Plan Report (HTML)

When the plan is complete, deliver it in two forms, always both:

1. **A short outline in the terminal** — one line per phase: number, name, and goal. Enough to see the shape of the plan.
2. **A detailed HTML file on disk**, whose path is printed as a link the user can paste into a browser for review.

**Write it to `~/.claude/phased-build-plans/`** (create the directory if absent), named `<YYYY-MM-DD>-<repo>-<branch-slug>.html` (use the repo from `git rev-parse --show-toplevel` and `git branch --show-current`; if there is no repo or branch, use a short slug of the project name). Deliberately **outside the repo** — a report inside the working tree can be committed by accident. Re-running on the same branch the same day overwrites the file; say so when it does. When the plan is revised before approval, rewrite the file in place and reprint the link.

**Local file only. Never publish it, and never use the Artifact tool for it** — it describes proprietary code and its audience is one person on this machine.

End the terminal output like this:

```
Full plan, with scope, acceptance criteria, and tests per phase:
  file:///Users/you/.claude/phased-build-plans/2026-10-16-my-app-feature-cancel-refund.html
  open it with:  open "$HOME/.claude/phased-build-plans/2026-10-16-my-app-feature-cancel-refund.html"

Approve the plan, or tell me what to change.
```

Print the `file://` URL on its own line so the terminal makes it clickable, and the `open` command underneath for when it is not.

The HTML must be self-contained: no CDN, no external fonts, no scripts. It follows the Writing Style above. Fill this template — an overview first, then one `<article>` per phase, in order:

```html
<!doctype html>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>phased-build plan — {repo} @ {branch}</title>
<style>
  :root { --bg:#fbfaf8; --fg:#1c1a17; --dim:#6b6660; --line:#e3ded6; --card:#fff;
          --accent:#245c3a; --tag:#efe9df; }
  @media (prefers-color-scheme:dark) { :root {
          --bg:#16151b; --fg:#e8e5e0; --dim:#9a948c; --line:#2c2a33; --card:#1d1c23;
          --accent:#8fd0a6; --tag:#2a2830; } }
  body { margin:0; padding:2rem 1.25rem 4rem; background:var(--bg); color:var(--fg);
         font:15px/1.55 ui-sans-serif,-apple-system,system-ui,sans-serif;
         max-width:60rem; margin-inline:auto; }
  h1 { font-size:1.35rem; margin:0 0 .3rem; }
  .meta { color:var(--dim); font-size:.85rem; margin-bottom:1.5rem; }
  nav { border:1px solid var(--line); border-radius:8px; padding:.75rem 1rem;
        margin-bottom:2rem; font-size:.9rem; }
  nav a { color:inherit; }
  h2 { font-size:1rem; text-transform:uppercase; letter-spacing:.06em; color:var(--dim);
       border-bottom:1px solid var(--line); padding-bottom:.4rem; margin:2.5rem 0 1rem; }
  article { background:var(--card); border:1px solid var(--line); border-radius:8px;
            padding:1rem 1.15rem; margin-bottom:1rem; }
  h3 { font-size:1.05rem; margin:0 0 .3rem; }
  .num { color:var(--accent); font-weight:700; margin-right:.4rem; }
  .tag { background:var(--tag); color:var(--dim); border-radius:4px; padding:.1rem .45rem;
         font-size:.75rem; margin-left:.5rem; }
  .goal { font-weight:600; margin:.2rem 0 .6rem; }
  dl { margin:0; } dt { font-size:.7rem; letter-spacing:.08em; text-transform:uppercase;
       color:var(--dim); margin-top:.8rem; }
  dd { margin:.2rem 0 0; } dd ul, dd ol { margin:.2rem 0; padding-left:1.3rem; }
  code { font:13px/1.4 ui-monospace,SFMono-Regular,Menlo,monospace; }
</style>

<h1>phased-build plan — {repo} @ {branch}</h1>
<div class="meta">{n} phases · {timestamp}</div>

<nav><strong>Approve or request changes in the terminal.</strong> Nothing is built until
you approve.<br>{jump links: Overview · Phase 1 · Phase 2 · … · Risks}</nav>

<h2>Overview</h2>
<article>
  <p>{Set the scene: what the project or ticket is, who it is for, and what changes for
  them when this is done. Plain language, a short paragraph or two.}</p>
  <p>{The shape of the plan: why it is split into these phases, in this order.}</p>
</article>

<h2>Phases</h2>
<article id="p1">
  <h3><span class="num">1.</span>{Phase name}<span class="tag">depends on: none</span></h3>
  <div class="goal">{One-sentence goal}</div>
  <p>{Context: what this part of the system does today, and why this phase comes here.}</p>
  <dl>
    <dt>Scope</dt>
    <dd><ul><li>{Specific item, with <code>file/module</code> names}</li></ul></dd>
    <dt>Acceptance criteria</dt>
    <dd><ol><li>{Testable criterion, in plain language}</li></ol></dd>
    <dt>Tests</dt>
    <dd><ul><li><strong>Unit:</strong> {…}</li><li><strong>Integration:</strong> {…}</li>
        <li><strong>Property / fuzz:</strong> {… or "not applicable"}</li></ul></dd>
  </dl>
</article>

<h2>Risks &amp; open questions</h2>
<article><ul><li>{Risk, what it would affect, and how the plan handles it}</li></ul></article>
```
`````

## 4. Begin (replace the last paragraph)

```markdown
Start by analyzing the requirements above and producing the phased implementation plan. Deliver it as described in **Plan Report (HTML)**: the terminal outline plus the HTML file link. Once the plan is approved, proceed with the three-agent workflow for Phase 1.
```
