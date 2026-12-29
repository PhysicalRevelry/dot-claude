---
name: comment-check
description: Audits the code comments a PR touched, plus the ones it silently falsified — concision, decision-vs-history, and accuracy against the code as it now stands. Run ONLY when explicitly requested — the user invokes /comment-check or asks in words to "check the comments on this PR" / "audit my comments" / "are my comments still accurate". Never invoke proactively: not after an edit, not before a commit, not because a PR was mentioned.
---

# Comment check

**Run only when explicitly asked.** If you are reading this without the user having
requested it by name, stop and do nothing.

Standalone comment audit for a PR's worth of changes. Runnable mid-PR on its own, and
also invoked as one agent of `/finalize-for-pr`. It is the single source of truth for
comment rules — `finalize-for-pr` delegates here rather than carrying its own copy.

**Never commit, push, comment on the PR, or mark it ready for review.** Report first.
Apply edits only after the user confirms them.

## Scope of what you may touch

Comments the diff **added or edited**, plus comments anywhere in the repo the diff
**falsified**. Pre-existing comments by other authors that the change did not touch and
did not invalidate are out of scope: scrub only what you add or edit.

## The four rules

1. **Concise.** A comment captures the decision. It does not explain the "why" at essay
   length and does not narrate how the code got here.
2. **Still accurate.** A comment outside the diff that describes code the diff changed
   must still be true. When it needs an update, the update states the new fact only —
   never what it used to be.
3. **Functional descriptions are present-tense only.** What the code does now. No
   history, in any form.
4. **Decision comments may carry their reason** — the reason that holds now. Not the old
   reasoning, not the decision it replaced, not the alternative that was rejected.

## 1. Scope the diff

The target is the repo and branch this was invoked in. **Nothing is searched for** — no
scan of other checkouts, no asking which repo.

```
toplevel = git rev-parse --show-toplevel
branch   = git branch --show-current
```

Stop — do not guess, do not widen the search — when:

- **An argument was passed.** This skill takes none. Say so and stop: check out the
  branch you want audited and re-run there. Do not silently audit the current branch
  instead, and do not fetch a PR by number.
- **Not inside a git work tree.** Say: cd into the repo checkout and re-run.
- **Detached HEAD** (`git branch --show-current` is empty). There is no branch to compare.
- **HEAD is the default branch.** Say: you are on `<base>`, there is nothing to audit.

**Base branch** — first of these that answers:

1. A PR exists for this branch — `gh pr view --json baseRefName,headRefName,title` — use
   its `baseRefName`. The PR's own base beats any guess.
2. `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
3. Offline fallback — `git ls-remote --symref origin HEAD`.

**Never use `git symbolic-ref refs/remotes/origin/HEAD`.** It is set at clone time and never
updated, so it can point at a branch that no longer exists. Do not "simplify" the chain above back
into it.

**Refresh the base ref, then diff:**

```
git fetch origin <base> --quiet
git diff $(git merge-base origin/<base> HEAD)...HEAD
```

The `fetch` is the only command in this skill that writes anything, and it writes one
remote-tracking ref — no working tree, no local branches, no commits, nothing pushed. It is
what makes the diff base current: a local `origin/main` that has fallen several commits
behind the real remote silently inflates the diff.

The working tree of this branch is the code the comments are checked against, so it is
always the right surrounding context — that is the point of being cwd-only.

## 2. Load the repo's codified rules

Read them before reviewing, and **cite the rule file rather than this skill** wherever
one exists — a repo rule carries weight this file does not.

**Discover them, do not assume them.** A directory name is not proof of what a checkout
codifies, and a second clone of a repo is still that repo:

```
ls <toplevel>/.claude/rules/
```

- **Directory exists** — read the files matching `*comment*`, then
  `grep -l comment <toplevel>/.claude/rules/*.md` to catch a comment convention filed
  under another name. Cite by filename.
- **Directory absent** — nothing is codified in this checkout. Raise findings as reviewer
  preference, not as a standard, and say which it is.
- Check `<toplevel>/CLAUDE.md` the same way.

Where these files turn up, expect roughly the following. **The file on disk wins** — this
is a summary to recognize them by, not a substitute for reading them:

- **A comments rule file** (often `comments.md`). No ticket refs; intent and contract, not
  history; client-facing API meaning in the schema description, not a code comment; the
  non-obvious why only, kept brief; a comment that states a guarantee is checked against
  the code, not just written.
- **A comment-conventions file.** Current behavior, never the change that produced it
  (including the rejected alternative); no ticket IDs; no forward-looking scope notes; one
  home per fact; anything over ~3–4 lines has to earn its length.

## 3. Four checks over the diff

Each produces findings anchored at `file:line`.

### A. Concision — rule 1

Flag a comment that:

- restates what the signature, type name, decorator, or `.filter`/`.where` clause already
  says;
- spends paragraphs on rationale where one clause carries the load;
- recounts how the code got here, or how the author arrived at the approach;
- carries design narrative, flow, or state-machine rationale that belongs in a canonical
  `docs/*.md`.

Anything past ~4 lines gets one question: *what is the one sentence the code cannot say?*
Keep that sentence and cut the rest. Length is earned — a load-bearing invariant that is
invisible from the signature (an ordering requirement, a race, a guard whose removal
breaks something subtle) justifies a long comment. Say the invariant and stop; do not also
recount how it was found.

### B. Decision vs. history — rule 4

A decision comment keeps the reason that holds **now**. Cut:

- superseded reasoning, and the decision this one replaced;
- the rejected alternative, and why it would have been wrong;
- `previously` / `used to` / `no longer` / `superseding` / `changed to` / `now also`;
- *"defense-in-depth, now redundant with X"* framings — say what the check guards and why
  it stays, not which newer gate made it redundant;
- ticket IDs (`ENG-123`, `JIRA-456`), which belong in the PR description and commit
  message;
- planning-session vocabulary that a reader outside the meeting cannot parse ("Phase-2
  path" — phase 2 of *what*, when the code establishes no phases);
- open design questions (`# open decision: retry 3 or 5 times?`) — the code should state the
  agreed behavior; open questions live in the ticket. A genuine *"the next dev must decide
  X before building Y"* TODO is fine; this is not that;
- forward-looking scope notes and roadmap state (`will be replaced once…`,
  `post-launch`) — these go stale exactly the way a ticket ID does.

### C. Functional descriptions state the current contract — rule 3

Covers docstrings, **test docstrings**, **migration docstrings**, and GraphQL
`description=`. All four are places the eye slides past on a self-review, and none of them
is exercised by the thing it describes.

- A test docstring names the contract the test pins **today** — not the implementation it
  was written against. (Example: *"not a hardcoded default"* described the prior
  implementation while the test now verifies the value is forwarded from upstream.)
- A migration docstring describes the migration's **contract**, never how it was generated
  or which PR autogenerated it.
- A GraphQL `description=` ships to clients in the SDL, so a stale one is a published lie.
  Also check the inverse: client-relevant meaning — units, format, nullability contract,
  any value a client round-trips back — sitting in a `#` comment where the schema's
  consumers cannot see it. Backend-only mechanics correctly stay a `#` comment.

### D. Accuracy against the final code — rules 2 and 3

Re-read every comment in the diff against the body **as it now stands**, not as it was
when the comment was written. The mechanism is review-round churn, not age: in all three
known instances the comment and the code it described were added in the same PR, and the
body kept moving after the prose stopped. Highest risk on a branch that went through
several review rounds or a mid-PR design pivot.

- **Absolutes** — *always, never, every, only, regardless* — a later special-case is
  exactly what falsifies them. (Example: a sort helper's docstring still said the `id`
  tiebreaker is always appended after the body learned to skip it when the primary sort is
  already `id`.)
- **Any "X, so Y" derivation** where Y was never re-derived after the code changed.
- **A claim about which of two errors a caller sees** — find the test that pins the split.
  If a test asserts they are distinguishable and the comment says they are not, the comment
  is usually the wrong one.
- **A claim that a state is unrepresentable** ("always set together", "cannot be null when
  X is") — grep for the constraint or validator that makes it so. One writer setting both
  fields is a property of that writer, not of the data. Either enforce it or soften it.
- **A claim naming a sibling as precedent** — open the sibling and check it is one.
- **Data that documents a rule the code no longer follows** — a threshold the predicate
  special-cases and ignores is a comment in table form.

## 4. The outside-the-diff sweep — rule 2

`git diff` structurally cannot show these, so hunt them deliberately. Callers' docstrings,
module headers, and sibling tests all describe the change from the outside, and none of
them appear in the diff.

For **each function, field, constant, or enum whose behavior changed**, grep its name
across the repo and read every hit that is a `#`/`//` comment, docstring, test docstring,
`description=`, or `docs/*.md` mention.

For docs, list the file's **tables first and read every row** whose subject the change
touches — do this before grepping prose. The grep tells you which doc; the table tells you
what is actually claimed, and a matrix cell holding `—` or `✅` holds no words for a phrase
grep to match while being the most precise statement of the contract in the file. A legend
defining the columns is part of the table. Grep at least two phrasings of the claim: the
first finds the sites that copied each other, the second finds the ones written
independently — and if the second finds anything, assume a third phrasing exists. Finish by
reading the changed sections top to bottom.

Every update written here obeys rule 2: state the new fact, never the old one alongside it.

## 5. Report

Two outputs, always both: a **scannable outline in the terminal**, and a **detailed HTML
file on disk** whose path is printed as a link. The outline is for triage — enough to
decide what to act on. The HTML carries the full evidence and the proposed replacements,
which are too wide and too many to read in a terminal.

Ordering in both: **D (accuracy) → step 4 (outside-diff staleness) → B and C (history in a
decision or a description) → A (concision)**. Accuracy first because a wrong comment is
invisible to every test and to CI, and survives until a human reads it.

**Number every finding, once, sequentially across all sections.** The number is how the user
confirms in step 6, and it must mean the same thing in the terminal and in the HTML.

### The terminal outline

Sections with counts, one line per finding: location, tag, and the claim in a clause. No
`now`/`code`/`propose` blocks here — those live in the HTML.

```
comment-check — my-app @ feature/cancel-refund
base main · merge-base 4f2e9a1 · 10 files · 7 findings

D. Accuracy (2)
  1. lib/order-states.ts:42        docstring says "always terminal", code added a retry path
  2. lib/hooks/use-refund.ts:88  "throws on both" — a test pins them as distinguishable
Outside-diff staleness (1)
  3. docs/order-actions.md:31    table row still claims Cancel is unavailable after shipping
B/C. History in a decision or a description (3)
  4. lib/order-states.ts:12        "previously gated on status" — superseded reasoning
  5. lib/api/refund.ts:57        ENG-123 ticket ref
  6. test/refund.test.ts:9       docstring describes the old implementation
A. Concision (1)
  7. lib/api/refund.ts:104       6 lines restating the signature

Full report, evidence, and proposed replacements:
  file:///Users/you/.claude/comment-check-reports/2026-09-10-my-app-feature-cancel-refund.html
  open it with:  open "$HOME/.claude/comment-check-reports/2026-09-10-my-app-feature-cancel-refund.html"

Confirm by number — "apply 4,5,6", "apply all mechanical", "skip 2".
```

Keep each line to one terminal width. Truncate the claim, never the location.

### The HTML file

**Write it to `~/.claude/comment-check-reports/`** (create the directory if absent), named
`<YYYY-MM-DD>-<repo>-<branch-slug>.html`. Deliberately **outside the repo** — a report file
inside the working tree can be committed by accident, and this skill never adds anything to
a diff it is reviewing. Re-running on the same branch the same day overwrites the file
rather than piling up; say so when it overwrites.

**Local file only. Never publish it, and never use the Artifact tool for it** — it quotes
proprietary source and its audience is one person on this machine.

Print the `file://` URL on its own line so the terminal makes it clickable, and the `open`
command underneath for when it is not.

Self-contained: no CDN, no external fonts, no scripts beyond the copy buttons. Fill this
template — one `<article>` per finding, in the numbered order:

```html
<!doctype html>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>comment-check — {repo} @ {branch}</title>
<style>
  :root { --bg:#fbfaf8; --fg:#1c1a17; --dim:#6b6660; --line:#e3ded6; --card:#fff;
          --now:#8a3d2f; --code:#5a4a1f; --prop:#245c3a; --tag:#efe9df; }
  @media (prefers-color-scheme:dark) { :root {
          --bg:#16151b; --fg:#e8e5e0; --dim:#9a948c; --line:#2c2a33; --card:#1d1c23;
          --now:#e0917f; --code:#d6c07a; --prop:#8fd0a6; --tag:#2a2830; } }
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
  .loc { font:13px/1.4 ui-monospace,SFMono-Regular,Menlo,monospace; }
  .num { font-weight:700; margin-right:.5rem; }
  .tag { background:var(--tag); color:var(--dim); border-radius:4px; padding:.1rem .45rem;
         font-size:.75rem; margin-left:.5rem; }
  .cite { color:var(--dim); font-size:.8rem; margin:.35rem 0 .8rem; }
  dl { margin:0; } dt { font-size:.7rem; letter-spacing:.08em; text-transform:uppercase;
       color:var(--dim); margin-top:.7rem; }
  dd { margin:.2rem 0 0; }
  pre { margin:0; padding:.55rem .7rem; border-radius:5px; background:var(--bg);
        border:1px solid var(--line); overflow-x:auto;
        font:13px/1.5 ui-monospace,SFMono-Regular,Menlo,monospace; white-space:pre; }
  .now pre { color:var(--now); } .code pre { color:var(--code); }
  .prop pre { color:var(--prop); }
  button { margin-top:.5rem; font:inherit; font-size:.8rem; padding:.25rem .6rem;
           border:1px solid var(--line); border-radius:5px; background:var(--bg);
           color:var(--dim); cursor:pointer; }
</style>

<h1>comment-check — {repo} @ {branch}</h1>
<div class="meta">base {base} · merge-base {sha} · {n} files · {k} findings · {timestamp}</div>

<nav><strong>Confirm by number in the terminal</strong> — e.g. “apply 4,5,6”, “apply all
mechanical”, “skip 2”. Nothing here is edited until you do.<br>
{jump links: D · Outside-diff · B/C · A, with counts}</nav>

<h2>D · Accuracy</h2>

<article id="f1">
  <div class="loc"><span class="num">1.</span>lib/order-states.ts:42<span class="tag">D: accuracy</span></div>
  <div class="cite">CLAUDE.md “Comments” — flag edge cases or important assumptions</div>
  <dl>
    <dt>Comment now</dt>
    <dd class="now"><pre>// An order in `shipped` is always terminal.</pre></dd>
    <dt>Code as it stands</dt>
    <dd class="code"><pre>48-53  a `shipped` order re-enters `pending` on refund</pre></dd>
    <dt>Proposed</dt>
    <dd class="prop"><pre>// An order in `shipped` is terminal unless it is refunded.</pre></dd>
  </dl>
  <button onclick="navigator.clipboard.writeText(this.previousElementSibling.querySelector('.prop pre').textContent)">Copy proposed</button>
</article>
```

Rules for the content, unchanged by the format:

- Cite the rule file when the repo codifies one, this skill's rule number when it does not.
- For a drift finding, the `Comment now` and `Code as it stands` blocks must sit side by
  side — the contradiction should be visible without scrolling.
- Every proposed replacement must itself pass all four rules — no `now also handles`, no
  `changed to`, no ticket ref, no paragraph where a clause will do.
- If there are no findings, still write the file and say so in one line. A run that found
  nothing is worth being able to point at.

## 6. Apply on confirm

Nothing is edited before the user confirms. They confirm **by the numbers from step 5** —
"apply 4,5,6", "apply all mechanical", "skip 2". Echo back which numbers you are about to
apply before touching a file.

- **Batch-confirm** mechanical scrubs: ticket refs, dropped history clauses, deleted
  planning vocabulary.
- **Confirm individually** anything that changes what a comment *claims* — an accuracy
  rewrite is a new assertion about the code and has to be right.

After applying, rewrite the HTML file in place so it reflects what landed: mark applied
findings as applied and leave the skipped ones open. The file is the record of the pass, so
a stale one is worse than none. Keep the same filename and reprint the link.

After applying, re-read each edited comment against its code once more. A fix written from
the finding rather than from the code is how the same failure comes back one round later.

## Living doc

When a real review comment lands on a comment pattern not covered here, offer to add it to
the personal reference, `finalize-for-pr/REFERENCE.local.md` (see that skill), under its
comment-accuracy or comment-durability theme (tagged `(comment-check)`), as a dated entry
with the PR reference and a short example. If that file does not exist, say so and stop.
Two rules for that file: every theme cites a real PR, and
nothing is called a team convention without checking whether the repo actually codifies it.
