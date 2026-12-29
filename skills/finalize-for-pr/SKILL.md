---
name: finalize-for-pr
description: Pre-PR finalization pass — CodeRabbit review, test coverage audit, and a check against the user's own recurring PR feedback patterns. Also builds that personal pattern reference from the user's PR history (build-reference). Run ONLY when explicitly requested — the user invokes /finalize-for-pr (optionally with build-reference) or asks in words to "finalize this for PR" / "get this ready for review" / "run the pre-PR check". Never invoke proactively: not because work looks finished, not after a commit or push, not because a PR was mentioned.
argument-hint: "[build-reference]"
---

# Finalize for PR

**Run only when explicitly asked.** If you are reading this without the user having
requested it by name, stop and do nothing.

Pre-PR gate. It runs after implementation, normally with a **draft PR already open**
(the intended flow: implement → open draft → CodeRabbit runs → run this → act on the checklist
→ mark ready for review).

**Never push, commit, comment on the PR, mark it ready for review, or open it.** The
only output is a checklist for the user to act on.

This is a living skill. When a real PR review surfaces a pattern not already in
`REFERENCE.local.md`, offer to add it (see *Updating the living doc*).

**With the argument `build-reference`**, skip everything below and go to *Building your
personal reference*.

## 1. Scope the diff

The target is the repo and branch this was invoked in. **Nothing is searched for** — no
scan of other checkouts, no asking which repo. The user runs this from inside the checkout
they have been working in.

```
toplevel = git rev-parse --show-toplevel
branch   = git branch --show-current
```

Stop — do not guess, do not widen the search — when:

- **Not inside a git work tree.** Say: cd into the repo checkout and re-run.
- **Detached HEAD** (`git branch --show-current` is empty). There is no branch to compare.
- **HEAD is the default branch.** Say: you are on `<base>`, there is nothing to finalize.

**Base branch** — first of these that answers:

1. A PR already exists for this branch —
   `gh pr view --json number,isDraft,headRefName,baseRefName` — use its `baseRefName`. The
   PR's own base beats any guess. Keep the `number`; step 2a needs it and should not
   rediscover it.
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

Also read the repo's own rules before reviewing — they are the codified half of what
follows, and citing them beats citing this file. **Discover them, do not assume them:**

```
ls <toplevel>/.claude/rules/
```

- **Directory exists** — enumerate it here and cite findings by filename. Each agent in
  step 2 reads only its own subset (coverage reads `testing.md` and `test-strength.md`,
  comment-check reads the comment rules), so nobody reads a thirteen-file rules directory
  end to end.
- **Directory absent** — nothing is codified in this repo. `REFERENCE.local.md` is the only
  written source, and findings are reviewer preference rather than standard. Say which it is.
- Check `<toplevel>/CLAUDE.md` the same way.

## 2. Fan out four agents in parallel

Launch these as **separate `Agent` calls in a single message**. Do **not** use the
Workflow tool — four agents is ordinary Agent-tool fan-out, not orchestration.

### a. CodeRabbit review

A draft PR usually already exists. Step 1 already looked it up — use the `number` it
found rather than searching again, and note that `gh` resolves against the current
checkout's remote, so it cannot stray to another repo.

- **PR exists and the bot has commented** — `gh pr view --json comments` plus
  `gh api repos/{owner}/{repo}/pulls/<n>/comments` (`gh` fills `{owner}/{repo}` from the
  cwd remote). Treat those as the review and validate that every unresolved thread is
  actually addressed in the current diff.
- **PR exists but CodeRabbit has not commented yet** — say so explicitly. "No bot
  comments yet" is *not* "clean"; check whether its run is still pending.
- **No PR yet** — invoke the built-in `code-review` skill at high effort against the
  diff from step 1.

Output: findings by severity, each with `file:line`.

### b. Test coverage audit

Identify new and changed **logic branches** — not just new files. Changed conditionals,
new error paths, new fields, new states.

Pick the approach from what the checkout actually contains, not from its directory name —
a second clone of a repo is still that repo.

- **`pyproject.toml` present** (Python) — `uv run pytest tests/ --cov=app
  --cov-report=term-missing`, then cross-reference uncovered lines against the diff. Also
  apply `.claude/rules/test-strength.md` if step 1 found it: a green new test proves
  nothing until you have seen it go red. For any new test in the diff, mutate the code it
  claims to pin and confirm it fails.
- **`package.json` or an `.xcodeproj`** (JS/TS, iOS) — no CLI coverage tool wired up. Read
  the diff against the existing test files and reason about what is untested. Flag gaps
  explicitly rather than guessing silently.

Output: a **suggested test case per gap** — not "add tests".

### c. Personal feedback-pattern check

Read `REFERENCE.local.md` in this skill directory: the user's own patterns, mined from
their PR history by `build-reference`. It is git-ignored and never committed, because it
quotes real reviewers.

- **File present** — check the diff, the commit messages, the code comments, and the PR
  description against each theme.
- **File absent** — skip this agent and say so in the status strip:
  `Patterns  skipped — no REFERENCE.local.md (run /finalize-for-pr build-reference)`.
  **Do not fall back to `REFERENCE.example.md`.** Its themes are a made-up sample of the
  format, and matching against them would report someone else's habits as the user's.

**Themes tagged `(comment-check)` in their heading (comment accuracy and comment
durability) belong to agent d — skip them here** and do not re-report what it finds.

Output: each match citing which theme it matches and the specific `file:line` or quoted
text.

### d. Comment check

Invoke the **`comment-check`** skill against the same diff from step 1. It owns the
comment rules outright — concision, decision-vs-history, current-contract-only functional
descriptions, accuracy against the final code, and the sweep for comments outside the diff
that the diff falsified (the reference's `(comment-check)` themes).

It is the only check here that catches a comment which is simply wrong: that failure
breaks no test and fails no CI job, so nothing else in this pass sees it.

Report its findings; **apply nothing** — confirmation happens in step 3 with everything
else.

It writes its own HTML report to `~/.claude/comment-check-reports/` and returns the numbered
outline plus that path. Keep its numbering intact — those become the `C` numbers in step 3,
and step 4 links to its report by anchor rather than re-rendering its findings.

## 3. Synthesize

Merge the four outputs into one prioritized checklist:

1. CodeRabbit findings, by severity
2. Coverage gaps
3. Comment findings, in the order and under the numbers `comment-check` returned them
4. Pattern matches

Propose a fix for each. **Apply nothing without the user confirming.** Cheap, mechanical
items (stripping a ticket ref, deleting a dead constant) can be batch-confirmed;
missing tests and CodeRabbit criticals get confirmed individually.

### Numbering

**Prefix every item by source** — four agents feed this checklist and a single sequence
would collide with the numbers `comment-check` already issued:

- `CR1…` CodeRabbit findings
- `T1…` coverage gaps (tests)
- `C1…` comment findings — **reuse `comment-check`'s own numbers exactly.** Do not
  renumber them; its HTML report is keyed to them.
- `P1…` pattern matches

The user confirms by these — "apply C4, T2", "apply all CR criticals", "skip P1".

## 4. Report

Two outputs, always both, matching `comment-check`: a **scannable outline in the terminal**
and a **detailed HTML file on disk** whose path is printed as a link.

### The terminal outline

Lead with a status strip — which agents ran and what state each finished in. A skipped or
inconclusive agent is a result and has to be visible; a missing section reads as "clean"
and that is the failure this whole pass exists to prevent.

```
finalize-for-pr — my-app @ feature/cancel-refund
PR #42 (draft) · base main · merge-base 4f2e9a1 · 10 files · +357/-121

  CodeRabbit    3 findings (1 critical, 2 minor) · 0 inline threads unresolved
  Coverage      no CLI tool for this toolchain — read against existing tests
  Comments      7 findings
  Patterns      2 matches · repo codifies nothing, both reviewer preference

CR. CodeRabbit (3)
  CR1 [critical] lib/api/refund.ts:57   refund path swallows a 409
  CR2 [minor]    lib/order-states.ts:88   redundant null guard
  CR3 [minor]    ...
T. Coverage gaps (2)
  T1  lib/order-states.ts:48   shipped→pending on refund — no test pins the transition
      suggest: "refunding a shipped order returns it to pending"
  T2  ...
C. Comments (7)                                   ← numbers from comment-check
  C1  lib/order-states.ts:42        "always terminal" contradicted by the retry path
  ...
P. Pattern matches (2)
  P1  theme 1  new branch at lib/api/refund.ts:57 with no test (reviewer preference here)
  P2  theme 11 PR description does not mention the state-machine change

Full report, evidence, and proposed fixes:
  file:///Users/you/.claude/finalize-reports/2026-09-10-my-app-feature-cancel-refund.html
  open it with:  open "$HOME/.claude/finalize-reports/2026-09-10-my-app-feature-cancel-refund.html"

Confirm by number — "apply C4, T2", "apply all CR criticals", "skip P1".
```

One terminal width per line. Truncate the claim, never the location.

### The HTML file

**Write it to `~/.claude/finalize-reports/`** (create the directory if absent), named
`<YYYY-MM-DD>-<repo>-<branch-slug>.html` — the same convention as `comment-check`, and
deliberately outside the repo so it cannot be committed into the diff under review.
Re-running on the same branch the same day overwrites it; say so when it overwrites.

**Local file only. Never publish it, and never use the Artifact tool for it** — it quotes
proprietary source and its audience is one person on this machine.

**Reuse the exact `<style>` block from `comment-check/SKILL.md` step 5**, so the two reports
read as one system, then append only these:

```css
.strip { display:grid; gap:.4rem; border:1px solid var(--line); border-radius:8px;
         padding:.85rem 1rem; margin-bottom:2rem; font-size:.88rem; }
.strip div { display:flex; gap:.6rem; }
.strip b { min-width:7rem; font-weight:600; }
.sev { border-radius:4px; padding:.1rem .45rem; font-size:.72rem; font-weight:700; }
.sev.critical { background:var(--now); color:var(--bg); }
.sev.minor    { background:var(--tag); color:var(--dim); }
.pending { color:var(--now); font-weight:600; }
.suggest { color:var(--prop); }
```

Structure, in checklist order — `CR`, `T`, `C`, `P`:

- **Header** — repo, branch, PR number and draft state, base, merge-base sha, file count,
  `+/-`, timestamp.
- **Status strip** (`.strip`) — one row per agent, carrying the same states as the terminal.
  CodeRabbit's row must distinguish *no findings* from *bot has not commented yet*; use
  `.pending` for the latter and say whether its run is still going. Coverage's row says
  which path it took — the coverage tool, or reading against existing tests.
- **`<article>` per item**, `id="cr1"`, `id="t1"`, `id="p1"`, built like `comment-check`'s:
  a `.loc` line with `.num` and the location, a `.cite` line, then a `<dl>`. What goes in
  the `<dl>` differs by source:
  - **CR** — a `.sev` pill in the `.loc` line; `Bot said` / `Code as it stands` /
    `Addressed?` for an unresolved thread, quoting the thread and the current code.
  - **T** — `Uncovered branch` / `Suggested test`, the suggestion in `.suggest` and phrased
    as the assertion it would make, never "add a test".
  - **P** — `Theme` citing `REFERENCE.local.md` by number and title, `Match` quoting the
    `file:line` or the PR-description text, and `Codified?` saying rule file or reviewer
    preference. Never present a reviewer preference as a standard.
- **Comments section** — do **not** re-render `comment-check`'s evidence here. One row per
  finding: its `C` number, location, and the one-clause claim, each linking into its report
  by anchor (`…/comment-check-reports/<file>.html#f4`). Its file is the authoritative record
  and gets rewritten when findings are applied; a second copy would drift from it. Link the
  section header to that file too.
- **Not run** — a closing section naming any agent that could not complete and why. Empty
  is fine; silent is not.

If a section has no items, keep the section and say so in one line. A pass that found
nothing in one dimension is worth being able to point at.

### After fixes land

Re-run only the agent whose scope changed — not the whole pass. Then **rewrite the HTML in
place**: mark applied items applied, leave skipped ones open, and re-stamp the sections that
did not re-run so it is clear they reflect the earlier state. Keep the filename and reprint
the link.

## Updating the living doc

When a real PR review comment lands on a pattern not in `REFERENCE.local.md`, or one
already there turns out to be stale or wrong, edit `REFERENCE.local.md` directly: a dated entry under
the right theme (or a new theme), with the PR reference and a short example. It is meant
to grow.

Two rules for edits, both learned from the research pass that built it:

- **Every theme cites a real PR.** No theme without a reference.
- **Never call something a team convention without checking the repo.** If it is
  codified, cite the rule file. If it is not, say it is a reviewer's preference. A rule
  in one repo is not a rule in its sibling repos — check each checkout separately.

## Building your personal reference (`build-reference`)

Turns the user's own PR review history into `REFERENCE.local.md`: the recurring things
human reviewers have asked them to fix, ranked by how often they recur. `REFERENCE.example.md`
shows the finished format with made-up data. Read it first and match its structure.

**The output quotes real reviewers. It stays on this machine.** Never commit it, publish it,
or paste it anywhere else.

### 1. Scope

Ask the user which GitHub account and which repos or orgs to mine. Default account:
`gh api user -q .login`. Show the PR list you are about to read and confirm before reading.

```
gh search prs --author <login> --limit 200 --json repository,number,url,title,createdAt
```

### 2. Collect

For each PR, read all three places review feedback lives:

```
gh pr view <n> -R <owner>/<repo> --json reviews,comments
gh api repos/<owner>/<repo>/pulls/<n>/comments --paginate
```

Keep only comments by **human reviewers**. Leave out:

- bots (logins ending in `[bot]`, CodeRabbit, Copilot) — agent a already covers that
  channel, and counting them would credit the bot's taste to the user's reviewers;
- the user's own comments and replies — several threads that look like reviewer
  feedback are the user answering a bot.

One exception: a pattern that only a line-by-line reader catches (a stale comment, for
example) may be kept even when only a bot found it. Say why in the provenance note.

### 3. Group into themes

- Group comments by the underlying habit, not by the file or feature they landed on.
- Rank themes by **how many PRs they appear in**, not by comment count. One chatty review
  must not outweigh a habit that shows up across many PRs.
- Drop a theme that appears in only one PR unless it was blocking.
- Tag the comment-accuracy and comment-durability themes `(comment-check)` in the heading.
  Agent d owns them; agent c skips them.

### 4. Write each theme

Follow `REFERENCE.example.md`:

- heading with frequency (`3/23 — repo-a + repo-b`);
- one or two short quoted examples, each with reviewer and PR reference;
- an **Instances** line listing the other PRs;
- a **Check:** paragraph: the question to ask of a new diff;
- whether it is **codified**: list `<toplevel>/.claude/rules/` and read `CLAUDE.md` in
  each repo. If a rule file covers it, cite the file. If not, say it is reviewer
  preference. Never call something a team convention without checking.

Then a **Ruled out** section: patterns that looked real but were not, and why.

Put a provenance header at the top: date, PRs read, PRs with human review, comment and
review-body counts, and the repos.

### 5. Save and guard

Write `REFERENCE.local.md` in this skill's directory. If that directory is inside a git
work tree, run `git check-ignore -q REFERENCE.local.md`. If the file is **not** ignored,
stop and tell the user before doing anything else: add it to `.gitignore` first.

Print the theme list (number, title, frequency) and the path.
