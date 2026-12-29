---
name: ticket-flow
description: Per-ticket delivery checklist — Linear analysis, plan, phased build, expert-review, draft PR, CodeRabbit, hooks-audit, comment-check, manual run, Android UAT — with a persistent state file per ticket so parallel sessions can resume and report status. Run ONLY when explicitly requested — the user invokes /ticket-flow (with a ticket ID, "status", "next", or "done") or asks in words to "start the ticket flow" / "where am I on this ticket" / "ticket status". Never invoke proactively.
argument-hint: "[TICKET-ID | status [--all] | next | done]"
---

# Ticket flow

**Run only when explicitly asked.** Invoking `/ticket-flow` is the explicit request for
every skill and command it calls (`phased-build-local`, `expert-review-local`, `hooks-audit`, `comment-check`) —
no second confirmation needed for those.

**Requires** the `phased-build-local` and `expert-review-local` commands in
`~/.claude/commands/`. They are built from savaki/dot-claude plus the add-ons in this
repo's `overlays/` folder (see `overlays/README.md`). If either is missing, stop at the step
that needs it and say so. Do not write the plan or the review yourself instead.

The user works several tickets in parallel sessions. This skill is the checklist that
keeps each one moving, and its state files are the shared memory between sessions.

## Non-negotiable rules

1. **Every section ends at a gate** (see *Section gates*). Never roll from one section
   into the next without the user's explicit go-ahead.
2. **Delegated reviews are run as specified, never substituted.** When a step names a
   skill, command, role or bot, that exact thing produces the output:
   - `phased-build-local` roles (Developer, Quality Engineer, Architect) each run as a
     **separate `Agent` subagent** — see step 2b.
   - `expert-review-local`, `hooks-audit` and `comment-check` are invoked with the **`Skill` tool**.
   - CodeRabbit findings come from **CodeRabbit's comments on the PR**.

   You (the orchestrating session) must **not** write a review yourself in place of
   any of these — not to save time, not because the change is small, not because you
   already read the code, not by "playing" several roles in one response. If the
   required tool or agent cannot run, **stop and tell the user**; do not fall back to
   your own review. Skipping or substituting one is a failure of the whole flow,
   even if the code is correct.

## State

One file per ticket: `~/.claude/ticket-flow/<TICKET-ID>.md`. Create the directory if
missing. Finished tickets move to `~/.claude/ticket-flow/done/`.

```markdown
---
ticket: ENG-123
title: <Linear title>
url: <Linear URL>
repo: <git rev-parse --show-toplevel>
branch: <branch>
pr: <PR URL, once opened>
updated: <ISO timestamp>
---

- [x] 1. Analyze ticket + related work
- [x] 2a. Plan — approved <date>
- [ ] 2b. Phased build
- [ ] 3. Expert review
- [ ] 4. Push + draft PR
- [ ] 5. CodeRabbit
- [ ] 6. Hooks audit
- [ ] 7. Comment check
- [ ] 8. Manual run
- [ ] 9. Android UAT

## Notes
### 1. Analysis
...
```

Rules:
- **Update the file at every gate** and whenever pausing for the user. Another session
  may read it at any moment.
- Notes are short: decisions made, deviations from plan, findings deferred (and why),
  blockers, UAT results, and paths to subagent reports. Not transcripts.
- A step in progress or blocked is `- [ ] 5. CodeRabbit — waiting on bot review`.
- If later work changes code after a step was checked (e.g. a UAT fix), append
  `— re-run needed` to steps 3/5/6/7 rather than unchecking them silently.
- **Older state files** (the step list has grown over time): match checklist lines by
  step **name**, not number. Renumber them to the current template, keep each line's
  status and notes, and insert any missing step as unchecked in its place (a single
  `2. Plan` line is 2a; add 2b). If a later step is already checked, ask the user
  whether to run the missing step or mark it `— n/a (predates step)`.

## Arguments

- **`status`** — **this workspace's ticket only.** Resolve the ticket the same way as
  `next` (Linear ID in the current branch name, else a state file whose `repo` +
  `branch` match the cwd). Read only that one state file — do not read or report
  other tickets. If nothing matches, say no ticket-flow ticket is tied to this
  workspace and stop. Print the status block below, then stop. Do not start any work.

  ```
  ── Status: <TICKET-ID> <title> ──
  Branch: <branch> · PR: <pr or "not opened"> · Updated: <updated>
  Checklist
    <the checklist lines from the state file, verbatim>
  Current: <first unchecked step> — <its status/blocker, or "not started">
  Open items
    - <deferred findings, re-run-needed steps, questions from Notes>   (or "None")
  Next: <step> <name> — <one line on what it will do> · run /ticket-flow next
  ```
- **`status --all`** — only when asked for explicitly: one table of every file in
  `~/.claude/ticket-flow/` (not `done/`): ticket · title · repo/branch · current step ·
  blocker · updated. Then stop.
- **`<TICKET-ID>`** — load that state file, or create it (step 1). Resume at the first
  unchecked step.
- **no argument / `next`** — resolve the ticket: Linear ID in the current branch name,
  else a state file whose `repo` + `branch` match the cwd. If nothing matches, ask.
  Then resume at the first unchecked step.
- **`done`** — confirm every step is checked (list any that are not and ask), then move
  the file to `done/`.

On resume, print the checklist first so the user sees where things stand, and check the
cwd matches the state file's `repo`/`branch`. If it does not, stop and say so — never
work a ticket from the wrong checkout.

## HTML reports

Steps 1 and 3 deliver their results as a local HTML report as well as in the terminal.

- **Path:** `~/.claude/ticket-flow/<TICKET-ID>-reports/<step>-<name>.html`
  (`1-analysis.html`, `3-expert-review.html`). Create the directory if missing. It is
  outside the repo on purpose, so it can never be committed. A re-run overwrites the
  file; say so when it does. Record the path in the step's Notes.
- **Local file only.** Never publish it and never use the Artifact tool for it. It
  describes proprietary code.
- **Self-contained:** no CDN, no external fonts, no scripts. Reuse the `<style>` block
  from the HTML template in `~/.claude/commands/phased-build-local.md` so all reports
  look the same, and follow that file's Writing Style section.
- **Terminal:** a short summary, then the link block, inside the gate's "Done" section:

  ```
  Full report:
    file:///Users/you/.claude/ticket-flow/ENG-123-reports/1-analysis.html
    open it with:  open "$HOME/.claude/ticket-flow/ENG-123-reports/1-analysis.html"
  ```

  Print the `file://` URL on its own line, expanded to the full absolute path (no `~`
  or `$HOME`), so it can be clicked or pasted into a browser.

## Section gates

Each numbered step (1, 2a, 2b, 3, 4, 5, 6, 7, 8, 9) is a section. **Every section ends with
a gate, including the mechanical ones.** At the gate:

1. Update the state file (check the step, write its Notes).
2. Post the gate summary, in this shape:

   ```
   ── Gate: <step> <name> complete ──
   Done
     - <what was done, concretely: files, commands, agents run, results>
   Deviations from plan
     - <what differed from the approved plan or this skill, and why>   (or "None")
   Open items
     - <deferred findings, risks, questions for the user>               (or "None")
   Checklist
     <the checklist lines from the state file>
   Next: <step> <name> — <one line on what it will do>
   Proceed?
   ```

3. **Stop and wait.** Only an explicit yes ("yes", "go", "proceed", "next") moves on.
   Anything else — a question, a correction, silence — means stay in this section.

"Deviations" is mandatory and must be honest: a skipped sub-step, a role run
differently than specified, a changed approach, an extra file touched, a test not
run. If you skipped or substituted any delegated review (rule 2), it goes here first,
and the section is not complete until the review runs as specified.

**Pauses inside a section** (in addition to the gate): finding triage (3, 5, 6, 7),
before any push or PR comment/reply (4, 5, 6, 7), the user's manual run (8), and UAT
failures (9).

## Steps

### 1. Analyze ticket + related work

Linear tools are loaded via ToolSearch (`+linear`).
- `get_issue` for the ticket: description, acceptance criteria, labels, parent,
  sub-issues, relations, attachments/linked PRs, comments.
- Related work: parent and sibling issues, `blocks`/`blocked by`/`related` relations,
  and `list_issues` in the same project. Note each one's status — in progress
  or done matters most.
- Code: `gh pr list --search "<ID>" --state all`, PRs linked from related issues,
  `git log --oneline --all --grep <ID>`, and the code paths the ticket touches.
- Write in Notes: what the ticket asks; acceptance criteria as a numbered list
  (steps 8 and 9 test against these — if the ticket has none, draft them and flag it);
  overlap/conflict with related work; open questions.
- Write `1-analysis.html` (see *HTML reports*) with these sections, in order:
  1. **Ticket** — what it asks and why, in plain language, with the Linear link.
  2. **Acceptance criteria** — numbered; mark any you drafted because the ticket had none.
  3. **Related work** — a table: issue/PR · relation · status · overlap or conflict risk.
  4. **Code involved** — the files and modules the ticket touches, and what each does today.
  5. **Open questions** — what must be answered before planning.

→ Gate (with the report link).

### 2a. Plan

Write the plan in the **`phased-build-local` planning format** (read
`~/.claude/commands/phased-build-local.md`): phases, each with goal, dependencies, scope,
acceptance criteria, and test categories. Also cover how each ticket acceptance
criterion is met and the risks (especially collisions with in-flight related work).
Respect the repo's `CLAUDE.md` and `.claude/rules/`. Follow its **Writing Style**, and
deliver the plan as its **Plan Report (HTML)** section describes: the terminal outline
plus the HTML file link, printed at the gate.

The plan is approved only by the user at the gate. Record the approved plan summary
(or its path) in Notes.

→ Gate (this is the plan approval).

### 2b. Phased build

If not already on a feature branch, create one first: Linear's suggested branch name
for the issue (`gitBranchName`/`branchName` in `get_issue`), else
`<id-lowercase>-<short-slug>`, cut from the freshly fetched default branch.

Then execute `phased-build-local`'s per-phase workflow **with real subagents**. For each
phase, in order, run three **separate, sequential `Agent` calls** (`general-purpose`;
sequential because they edit the same tree):

| Order | Role | Prompt must include |
|---|---|---|
| 1 | Senior Developer | Its full Agent 1 section and the Writing Style section from `phased-build-local.md`, the phase spec, repo rules, tech stack |
| 2 | Senior Quality Engineer | Its full Agent 2 section and the Writing Style section, the phase spec, the Developer's report |
| 3 | Senior Architect (Review) | Its full Agent 3 section and the Writing Style section, the phase spec, the Developer + QE reports |

- Each agent writes its report to the session scratchpad as
  `reviews/phase<N>-{dev,qe,arch}.md` and returns a short summary.
- **Do not** implement a phase yourself, merge two roles into one agent, review
  the code yourself in place of the QE or Architect, or skip a role for a "trivial"
  phase. Your job in 2b is to brief agents, run the test suite and analyzer between
  agents, and keep the state file current.
- Before calling an agent, say which phase and role you are starting. If you notice
  that you have done any role's work yourself, stop, say so, and run the agent.
- After the last phase: run the full test suite and analyzer.

Record in Notes, per phase: the three report paths, what each role changed, and
the test results. The gate's "Done" section lists every agent that ran (phase ×
role). If that list is not 3 × number of phases, the section is not complete.

→ Gate.

### 3. Expert review

Run the tests first. Then invoke `expert-review-local` **with the `Skill` tool** — do not
write a three-expert review yourself. It reads uncommitted and staged changes. If work
is already committed on the branch, pass it the instruction to review
`git diff $(git merge-base origin/<base> HEAD)` instead.

Write `3-expert-review.html` (see *HTML reports*). It holds the skill's output
**complete and unedited** — the individual reviews table, the debate, and every
P0–P3 item. Add one extra column to the improvements, clearly labelled as your
recommendation (fix / skip + reason). Do not reword, merge or drop the skill's
findings.

In the terminal, give the P0–P3 list in short form with your recommendation per item,
then the report link. **Pause for triage.** Apply the agreed fixes, re-run tests, record deferred items
with reasons.

→ Gate.

### 4. Push + draft PR

Do **not** use `/push` — it checks out `main`, which fails when another worktree has
it checked out.

Show the proposed commit message, branch, and PR title/body. **Pause.** Then:
- stage deliberately (no binaries/secrets), commit, `git push -u origin <branch>`
- `gh pr create --draft` with the Linear ID in the title, the Linear URL, a summary,
  the acceptance criteria as a checklist, and deferred items/assumptions
- record `pr:` in the state file

→ Gate.

### 5. CodeRabbit

Fetch bot output from all three places — review bodies, inline comments, issue comments:
```
gh pr view <n> --json reviews,comments
gh api repos/{owner}/{repo}/pulls/<n>/comments --paginate
```
- **CodeRabbit has not reviewed yet** — that is not "clean", and you must not
  substitute your own review. Mark the step `waiting on bot review` and offer to wait
  (Monitor with an until-loop on the API, ~60s polling) or stop so the user can come
  back with `/ticket-flow next`.
- Otherwise list findings by severity with fix/skip recommendations. **Pause for
  triage**, apply fixes, run tests, and **pause again** before pushing or replying
  to/resolving threads on the PR.

→ Gate.

### 6. Hooks audit

Flutter projects only. Invoke `hooks-audit` **with the `Skill` tool** (branch mode)
— do not do the audit yourself. If it reports n/a (not a Flutter hooks project), mark
the step done as `- [x] 6. Hooks audit — n/a (not Flutter)` and go to the gate.

Present its findings under its own numbers (H1…). **Pause for triage.** It applies the
approved moves and runs tests/analyze; push only after the user approves. Record
applied, deferred and skipped H#s in Notes.

→ Gate.

### 7. Comment check

Invoke `comment-check` **with the `Skill` tool** on the branch. Present its findings
under its own numbers. **Pause for triage**, apply fixes, and push only after the user
approves.

→ Gate.

### 8. Manual run

The user runs the branch themselves before UAT. Prepare everything they need, then
**pause** while they run it.

**Behavior table.** Build it from the branch diff
(`git diff $(git merge-base origin/<base> HEAD)`), the acceptance criteria from step 1,
and must-check items flagged by steps 3, 5, 6 and 7. One row per behavior that is **new or
changed on this branch** — not existing behavior:

| # | AC | Action in the app | Expected new behavior | Reachable from client? |
|---|---|---|---|---|
| B1 | AC1 | Sign out while an upload is in progress | Upload is cancelled and the "Upload stopped" banner shows after sign-in | Yes |
| B2 | AC4 | … | … | No — needs the server to return a 503 mid-upload |

- "Action" is concrete taps and inputs a person can follow, including the test data
  that triggers it (e.g. "upload a video with no audio").
- "Reachable" is **Yes**, **Hard** (possible but slow, flaky, or timing-dependent —
  say why), or **No** (needs backend state, error injection, or a race the client
  cannot force — say what).

**Setup steps.** A numbered list the user can follow from a cold start, with exact
commands from the repo's docs (do not guess; ask if not documented):
1. Checkout: worktree path and branch (and the base PR, if stacked).
2. Build + install command, target device, and whether an uninstall/clean install is
   needed (ask before uninstalling anything on their device).
3. Environment (dev/staging), account, feature flags, and test data to prepare.
4. Any reset between rows (clear app data, new project, sign out).

**Unreachable states.** If any row is **No** or **Hard**, offer to make screenshots of
those states. Do not start until the user says yes. When they do:
- Add a temporary preview entrypoint (e.g. `lib/main_<id>_preview.dart`) that renders
  the **real** widgets with fixed inputs for each state, inside the normal screen
  chrome. Do not change production code to do this.
- Run it on the device/emulator and capture with `adb exec-out screencap -p`. Save to
  `~/.claude/ticket-flow/<ID>-uat/device-renders/<row>-<state>.png`, plus a
  `contact-sheet.png`.
- **Delete the entrypoint afterwards. It is never staged or committed** — confirm with
  `git status` and say so at the gate.
- In Notes, record which rows are renders and exactly what was faked.

Post the setup steps, the table, and the screenshot offer (if any), then **pause**.
Record the user's result per row (pass / fail / note). Failures go back through a fix,
tests, a push (with approval), and `— re-run needed` on steps 3/5/6/7.

→ Gate.

### 9. Android UAT

Test the acceptance criteria from step 1 on an emulator, driven by Claude. Use the
step 8 behavior table as the test list: drive every **Yes** and **Hard** row, and
for **No** rows point to the step 8 renders instead.

1. **Build** — find the repo's Android build/install command (CLAUDE.md, README,
   `package.json` scripts, `gradlew` tasks). Do not guess; ask if not documented.
2. **Emulator** — `adb devices`. If none, list AVDs with
   `~/Library/Android/sdk/emulator/emulator -list-avds` (it is not on PATH), use the
   repo's documented AVD or `Pixel_7`, and start it in the background. Wait for
   `adb shell getprop sys.boot_completed` to return `1`.
3. **Install and launch** the build.
4. **Drive** per criterion:
   - screen: `adb exec-out screencap -p > <file>.png`, then Read the image
   - element coordinates: `adb shell uiautomator dump /sdcard/ui.xml && adb shell cat /sdcard/ui.xml`
   - act: `adb shell input tap X Y` / `input text '...'` / `input swipe ...` / `input keyevent ...`
   - Save screenshots under `~/.claude/ticket-flow/<ID>-uat/`.
5. **Record** in Notes: each criterion → pass/fail, with what was checked and the
   screenshot path. Also note anything off-criterion that looks broken, and any
   must-check items flagged by earlier reviews.

Any fail → **pause** with the evidence. Fixes go back through tests, a push (with
approval), and `— re-run needed` on steps 3/5/6/7.

→ Final gate: all pass → tell the user the PR is ready to mark ready-for-review (never
do that yourself), and offer `/ticket-flow done`.
