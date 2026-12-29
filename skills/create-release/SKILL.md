---
name: create-release
description: Cut a Flutter app release — write plain-language Google Play "What's new" notes from PRs + Linear tickets since the last version bump, bump the pubspec.yaml version, open a ready-for-review PR, merge when CI passes, then watch main CI and alert. Run ONLY when explicitly requested — the user invokes /create-release <version> (e.g. /create-release 1.1.3) or asks in words to "create a release" / "cut release 1.1.3". Never invoke proactively.
argument-hint: <version e.g. 1.1.3>
---

# Create Release

**Run only when explicitly asked.** If you are reading this without the user having
requested it by name, stop and do nothing.

Input: `$ARGUMENTS` = new version name, e.g. `1.1.3`. If missing or not `X.Y.Z`, stop and ask.

Flow: **preflight → release notes (HTML) → bump + PR → PR CI → merge → main CI → alert.**
The release notes come first so the user can review them while CI runs.

Every HTML link given to the user is a **complete `file://` URL** to an absolute path
(e.g. `file:///Users/you/releases/my_app/1.1.3/release-notes.html`), printed
alone on its own line so it copies cleanly. Percent-encode spaces.

## 1. Preflight

Run from inside the app repo checkout. Nothing is searched for.

```
toplevel = git rev-parse --show-toplevel
git status --porcelain          # non-empty → STOP: "Working tree dirty — commit or stash first."
git fetch origin main --tags
```

- `pubspec.yaml` at `toplevel`. If absent, list `pubspec.yaml` files containing a
  `version:` line and ask which one. Use that path everywhere below as `PUBSPEC`.
- `APP` = `name:` value from `PUBSPEC`.
- `REPORT_DIR` = `~/releases/<APP>/<version>/` (create it).
- Current version line on **origin/main**: `git show origin/main:<PUBSPEC> | grep -E '^version:'`.
  Split into `CUR_NAME` and optional `+BUILD`.
- **Resume check:** if branch `release/<version>` exists on origin or an open PR has head
  `release/<version>` (`gh pr list --head release/<version> --state open --json number,url`),
  tell the user you are resuming, skip to step 4 (watch PR CI) for that PR. Regenerate
  notes only if the user asks.
- If a merged PR already exists for `release/<version>`, skip to step 6 (watch main CI).
- Otherwise new version must be **strictly greater** than `CUR_NAME` (semver compare).
  Equal or lower → STOP and say so.

## 2. Release notes

### 2a. Find the last release

The last release = most recent commit on origin/main that changed the `version:` line:

```
LAST_SHA  = git log origin/main -G'^version:' --format=%H -1 -- <PUBSPEC>
LAST_DATE = git show -s --format=%cI $LAST_SHA
```

If none found, ask the user for a starting commit/date.

### 2b. Gather sources

1. **Merged PRs** since `LAST_DATE` into main:
   ```
   gh pr list --state merged --base main --limit 200 \
     --search "merged:>=<LAST_DATE>" \
     --json number,title,body,headRefName,mergedAt,url,labels
   ```
   Drop PRs merged before `LAST_DATE` (search is date-granular) and earlier release PRs
   (head `release/*`).
2. **Linear tickets**: extract IDs matching `[A-Z][A-Z0-9]+-\d+` from each PR's title,
   body and branch name. Load the Linear tools (`ToolSearch` → `+linear`, then the get-issue tool)
   and fetch each issue's title, description, labels. If Linear is unavailable, continue
   with PR data only and note it in the report.

Do **not** use commit messages or the code diff as sources.

### 2c. Classify each PR

| Bucket | Goes in notes as |
|---|---|
| New feature (something users can now do) | Its own bullet |
| User-facing change to behavior, flow, or design (new screen layout, changed button, new setting, copy changes users notice) | Its own bullet |
| Bug fix, crash fix, security fix, performance, stability | Collapsed into the single bullet **"Bug fixes and performance updates."** |
| Internal only (refactor, tests, CI, tooling, dependency bumps with no visible effect, docs) | Omitted. Counts toward nothing. |

Use the Linear ticket (type/labels/description) to break ties — it usually describes the
user impact better than the PR. Several PRs for one feature → one bullet.
Add the "Bug fixes and performance updates." bullet only if at least one PR landed in that bucket.
Put it last.

### 2d. Write the bullets

Audience: app users on Google Play. Rules:

- One short sentence per bullet, ideally ≤ 12 words. High level.
- Plain everyday words. No jargon, no ticket IDs, no PR numbers, no internal names,
  no technical terms (API, cache, widget, refactor, endpoint, state, etc.).
- Describe the benefit or what the user sees: "You can now save searches for later."
  not "Added saved-search persistence layer."
- Present tense or "You can now…". End each with a period.
- Never describe specific bugs or security issues.
- Format each line as `• <sentence>`.

**500-character limit** (Google Play "What's new", per language): count the full
plain-text block including bullets and newlines. Over 500 → merge related bullets,
shorten wording, then drop the least significant UI tweaks. Never drop the bug-fix
bullet. Record anything dropped in the report.

### 2e. HTML report

Write `REPORT_DIR/release-notes.html` — self-contained, inline CSS, readable in light
and dark (`prefers-color-scheme`). Contents:

1. Header: app name, version, date, range (`LAST_SHA` short → origin/main), PR count.
2. **The notes** in a `<pre>`-style box exactly as they'll be pasted, with a
   **Copy** button (`navigator.clipboard.writeText`) and a live character count
   `N / 500` (red if over).
3. **Where each bullet came from**: table of bullet → PR links + Linear ticket IDs.
4. **Rolled into "Bug fixes and performance updates"**: collapsed `<details>` list of PRs.
5. **Omitted as internal**: collapsed `<details>` list of PRs.
6. **Dropped for length** (if any).

Print to the user: the bullets as plain text, char count, and the `file://` link on its own line.
Do not wait for approval — continue to step 3.

## 3. Bump version and open PR

```
git switch -c release/<version> origin/main
```

Edit only the `version:` line in `PUBSPEC`: replace the name part, **keep `+BUILD`
exactly as it was** (e.g. `1.1.2+41` → `1.1.3+41`; no `+` before → none after).
Verify with `git diff` that exactly one line changed.

```
git add <PUBSPEC>
git commit -m "chore(release): bump version to <version>"
git push -u origin release/<version>
gh pr create --base main --head release/<version> \
  --title "Release <version>" --body "<body>"
```

PR is created **ready for review** (no `--draft`). Body: version change line
(`1.1.2+41 → 1.1.3+41`), the release-notes bullets, and the
`🤖 Generated with [Claude Code](https://claude.com/claude-code)` line. Print the PR URL.

## 4. Watch PR CI

1. Wait for checks to register: poll `gh pr checks <n>` every 10s, up to 20 times.
   None appear → STOP: "No CI checks registered on PR — not merging." (Never merge
   without confirmed passing checks.)
2. Watch: run `gh pr checks <n> --watch --interval 30` with Bash `run_in_background: true`
   and wait for the completion notification. Timeout: 45 minutes total.
3. Read final state: `gh pr checks <n> --json name,state,bucket,link`.
   - All `pass` (or `skipping`) → step 5.
   - Any `fail`/`cancel` → **failure report** (below) with `CONTEXT=pr`, then STOP.
     Leave the PR open. Tell the user: fix, push to `release/<version>`, then rerun
     `/create-release <version>` to resume.
   - Timeout / unknown → STOP and report; do not merge.

## 5. Merge

```
gh pr merge <n> --squash --delete-branch
```

Squash disallowed → retry with `--merge --delete-branch`. **Never use `--admin`.**
Merge blocked (required review, protection) → STOP, tell the user what is blocking,
give PR URL.

Capture the merge commit: `gh pr view <n> --json mergeCommit -q .mergeCommit.oid` → `MERGE_SHA`.
Then `git switch main && git pull --ff-only origin main`.

## 6. Watch main CI

1. Find runs for the merge commit (poll every 15s, up to 20 times until at least one appears):
   ```
   gh run list --branch main --commit <MERGE_SHA> --json databaseId,workflowName,status,conclusion,url
   ```
   None appear → alert "No CI runs on main for <version>" and finish.
2. For each run: `gh run watch <id> --exit-status --interval 30` with `run_in_background: true`.
   Wait for all to finish. Timeout: 60 minutes total.
3. Re-read conclusions with `gh run list` (same query).
   - All `success` → alert ✅.
   - Any failure → **failure report** with `CONTEXT=main`, then alert ❌ including the link.

## 7. Alert

Send both:

```
osascript -e 'display notification "<message>" with title "Release <version>" sound name "Glass"'
```

and a push notification (`ToolSearch` → `select:PushNotification`, then call it) with
the same message. Messages:

- ✅ `"<APP> <version>: main CI passed."`
- ❌ `"<APP> <version>: main CI failed — see report."`
- ⚠️ timeout/no runs: say so.

Finish with a terminal summary: version change, PR URL, merge SHA, main CI result,
release-notes `file://` link, failure-report `file://` link if any.

## Failure report (PR or main CI)

For each failed run/check:

```
gh run view <run-id> --log-failed        # trim to the relevant error region
gh run view <run-id> --json jobs         # which jobs/steps failed
```

Read the referenced source files as needed to diagnose. For each failure determine:
what failed (job → step), the actual error (quoted, trimmed), likely cause, and the
concrete fix (files + what to change). Say plainly if the failure looks flaky/unrelated to
the version bump (e.g. infra, network, a test unrelated to pubspec) and whether a re-run
is the fix.

Write `REPORT_DIR/ci-failure-<CONTEXT>.html` — same self-contained style as the notes
report:

1. Header: version, PR or commit link, run links, timestamp.
2. Summary: one line per failure — what broke, what to do.
3. Per failure: job/step, error excerpt in `<pre>`, diagnosis, fix steps.
4. "How to continue": for `pr` → push fix to `release/<version>`, rerun
   `/create-release <version>`; for `main` → open a fix PR (release already merged).

Print the summary and the `file://` link on its own line. **Do not attempt fixes.**
