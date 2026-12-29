---
name: hooks-audit
description: Flutter-only audit that business logic lives in `use_*.dart` hooks, not in screen/widget files — flags misplaced logic, proposes where it moves, and applies the moves the user approves. Run ONLY when explicitly requested — the user invokes /hooks-audit (optionally with --all) or asks in words to "run the hooks audit" / "check logic is in the hooks", or ticket-flow calls it. Never invoke proactively.
argument-hint: "[--all]"
---

# Hooks audit

**Run only when explicitly asked** (or called by `ticket-flow`). If you are reading
this without that, stop and do nothing.

The rule being enforced: screens and widgets render UI; business logic and state live
in `use_*.dart` hook functions that return a state class. This is what the audit checks.

**Never commit, push, or comment on a PR.** Output is a numbered findings list. After
the user triages it, apply only the fixes they approved.

## 1. Applicability

Read `pubspec.yaml` at `git rev-parse --show-toplevel`. It must declare `flutter` and
`flutter_hooks` (or `hooks_riverpod`). If not, say "hooks-audit: n/a (not a Flutter
hooks project)" and stop. `ticket-flow` records this as `n/a`.

## 2. Standard

Read the repo's `CLAUDE.md` (hook pattern / architecture sections) and
`.claude/rules/`. Where they state the rule, **cite them** in findings. If the repo
states no hook convention, say so up front: findings are this skill's default, not
repo standard.

## 3. Scope

**Default — branch mode.** Resolve the base: the open PR's base
(`gh pr view --json baseRefName`), else
`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`. Do not use
`git symbolic-ref refs/remotes/origin/HEAD` — it can be stale. Then:

```
git fetch origin <base> --quiet
git diff --name-only $(git merge-base origin/<base> HEAD)   # committed + working tree
git ls-files --others --exclude-standard                    # new untracked files
```

Scan **every touched widget file in full**, so that new code next to old violations is
seen. For each finding, mark it **new** (in lines this branch added or changed) or
**pre-existing** (elsewhere in a touched file).

**`--all` — repo mode.** Every widget file in the repo. For a large tree, split by
top-level directory across parallel `Explore` agents, each given sections 4–5 of this
skill verbatim. Merge and number the results yourself.

**Widget files** = `*.dart` under `lib/screens/`, `lib/components/`, `lib/overlays/`,
`lib/widgets/` (plus any UI directory the repo's CLAUDE.md names), **excluding**
`use_*.dart`, `*.g.dart`, `*.freezed.dart`, and generated GraphQL output.

For each widget file, also read its sibling `use_*.dart` (if any) so you know where
logic should go and whether a hook already does part of it.

## 4. What to flag

Flag in widget files:

| Code | Logic |
|---|---|
| L1 | `async`/`await`, `Future` handlers, `try`/`catch` defined in the widget |
| L2 | Calls to services, repositories, GraphQL clients, platform channels |
| L3 | `ref.read`/`ref.watch`/`ref.listen` of business or data providers (watching a pure UI/theme provider is fine) |
| L4 | `useState`/`useRef`/`useEffect`/`useMemoized`/`useStream`/`useFuture` holding or reacting to **domain** state |
| L5 | Data transforms — filtering, sorting, grouping, mapping models to derived values |
| L6 | Business rules — status ladders, eligibility/permission checks, decisions on model fields beyond "show X when flag Y" |
| L7 | Navigation/routing **decided from data** (where to go), side-effect sequences (do A, then B, then navigate) |
| L8 | Analytics/logging events, timers, stream subscriptions, polling |

**Allowed** in widgets — do not flag:
- Layout, styling, theming, and `MediaQuery`/`LayoutBuilder` sizing.
- Picking which widget to render from state flags/values the hook already computed.
- Passing the hook's callbacks to `onTap`/`onPressed` (including a one-line lambda that
  only forwards arguments).
- **Purely visual ephemeral state**: `useAnimationController`, `useTextEditingController`,
  `useFocusNode`, `useScrollController`, `useTabController`, and `useState` for
  expanded/collapsed, hover, selected tab, and similar values that never reach data,
  network, or business decisions. If that state starts to drive business logic
  (e.g. text controller value is validated or submitted in the widget), flag the
  logic part.
- Calling feature hooks (`useExample(...)`) at the top of `build()`.

**Grey areas** (e.g. a presentational formatter, a `Navigator.pop` after a hook
callback, `StatefulWidget` lifecycle code) are listed under "Questions", not as
findings.

## 5. Findings

For each finding, record:
- `file:line` range, code (L1–L8), **new** or **pre-existing**
- what the logic does (one line)
- why it is a finding (cite the repo rule)
- **proposed destination**: an existing hook (`use_x.dart` → field/handler on `XState`), a
  new `use_<feature>.dart` next to the screen, or — for pure functions with no state — a
  model/util, offered as an alternative
- test impact: which widget tests cover it now, and where the hook test goes
  (`test/hooks/use_<feature>_test.dart` or the repo's equivalent)

Report:

```
hooks-audit — <branch> vs <base> (<n> widget files, mode: branch|all)
Standard: CLAUDE.md "<hook pattern section>" | skill default

H1 [L1 new]         lib/screens/x/x_screen.dart:88-112  submit flow awaits ProjectService + navigates
   → useX(): add handleSubmit to XState; screen calls state.handleSubmit
   tests: x_screen_test covers tap; add test/hooks/use_x_test.dart
H2 [L5 pre-existing] ...

Questions
Q1 lib/components/ui/date_label.dart:20  formatter — keep (presentational) or move?

Summary: <n> new, <n> pre-existing, <n> questions
```

Order: new before pre-existing, then by severity (L1–L3, L6, L7 before L4, L5, L8).
**Pause for triage.** the user picks which to fix, defer, or skip.

## 6. Apply approved fixes

For each approved finding:
- Move the logic into the hook. Expose it on the state class as a value or handler,
  following the repo's convention (immutable state class, `required` named
  params, hook takes `ref`/`context` as needed).
- The widget reads `state.*` only. **Behavior must not change.** This is a move, not a
  redesign.
- Add or update hook tests for the moved logic. Keep existing widget tests passing.
- Run the repo's test and analyze commands (e.g. `fvm flutter test`,
  `fvm flutter analyze` — use what CLAUDE.md documents).

Then report: applied (H#s, files), deferred/skipped with reasons, test/analyze
results. Do not commit. The caller (the user or `ticket-flow`) handles push.
