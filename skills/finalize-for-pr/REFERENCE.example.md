# Recurring PR feedback patterns — EXAMPLE

> **This is a made-up sample.** Every reviewer, repo, PR number, and code snippet below
> is invented to show the format. Your real reference is `REFERENCE.local.md`, built from
> your own PR history with `/finalize-for-pr build-reference`. It is git-ignored, because it
> quotes real reviewers. `finalize-for-pr` never reads this example as if it were yours.

**Provenance.** Built 2026-01-15 from a pass over all 40 PRs authored by `you`; **25 carry
real human review activity**: 160 inline comments and 30 review bodies across
`acme/api` (14 PRs), `acme/web` (9), and `acme/ios` (2). Reviewers: `reviewer-a` (70
comments), `reviewer-b` (45), `reviewer-c` (30), `reviewer-d` (15).

CodeRabbit and Copilot findings are **excluded**, because agent a covers that channel.
Several threads that look like reviewer findings are actually you replying to a bot. Themes
are ranked by how many of the 25 PRs they appear in.

**One deliberate exception: theme 4** (comments describing superseded behavior). Most
instances came from a bot, and it is kept anyway. A stale comment is invisible to every
test and to CI, so the tool that reads every line of the diff is simply the one most likely
to catch it first.

**Where a theme is codified**, cite the rule file rather than this doc. Find out by listing
`<toplevel>/.claude/rules/` in the checkout being reviewed. Where a checkout has no rules
directory and no `CLAUDE.md`, nothing is codified. Themes are then reviewer preference, not
standard, and should be raised that way.

---

## 1. Tests for every new branch (11/25 — all three repos)

The most common comment by a wide margin. The shape is near-identical every time: *"I see
the new branch, but I couldn't find a test that exercises it."* It lands on error paths,
retry branches, limits, empty states — anything the happy path doesn't touch.

> **question [non-blocking]:** What happens when the payment provider times out in
> `capture_payment`? The new `except TimeoutError` branch marks the order `failed`, but I
> couldn't find a test that drives it. — reviewer-a, api#212

Instances: provider timeout (api#212); page-size cap on `/orders` (api#230); empty-cart
state (web#88); offline banner (ios#41).

**Check:** for every new or changed conditional, error path, state, and defensive branch in
the diff — is there a test that goes red if it breaks? A green new test proves nothing until
you have watched it fail.

---

## 2. The second run is the broken one (6/25 — api + web)

Retry, redelivery, re-entry, refetch. The first pass through new code is fine; the bug is on
the path taken when the same code runs again over state the first run left behind.

> **issue [blocking]:** Stripe redelivers webhooks. If `handle_invoice_paid` runs twice,
> the second run sends a second receipt email, because the "sent" flag is written after the
> email goes out. — reviewer-b, api#219

Instances: webhook redelivery (api#219); nightly job re-run after a partial failure
(api#241); form state kept when the user navigates back into a finished wizard (web#95).

**Check:** for each new stateful path — what happens on the *second* entry? Redelivered
event, job retried after failure, query refetched, user going back into a completed step.

---

## 3. Things that shouldn't ship: dead weight and local-only config (4/25 — all repos)

Code, config, and files that nothing uses, and local tooling landing in shared files.

> Can you drop `.scratch/` from this PR and add it to `.gitignore`? — reviewer-a, api#204

Instances: a scratch directory (api#204); an unused feature flag left after a design change
(web#101); a delegate method nothing calls (ios#39).

**Check:** name the consumer of every constant, flag, migration, and file in the diff. If the
design changed mid-PR, re-walk what the earlier design justified.

---

## 4. Comments that describe the behavior the code *used to* have (3/25 — api) (comment-check)

A comment that was accurate when written and false by the time the PR is opened. The cause
is review-round churn, not age: the comment and the code were often added in the same PR,
and the code kept changing after the comment stopped.

> **Docstring is stale.** `apply_discount` says "discounts never stack", but lines 40–44
> now allow a loyalty discount on top of a promo code. — CodeRabbit, api#226

**Check:** re-read every comment in the diff against the final code. Watch absolutes —
*always, never, only* — and any "X, so Y" where Y was never re-derived. Then grep for
comments *outside* the diff that describe what the diff changed.

---

## 5. Contract compatibility and cross-PR order (3/25 — api + web)

A change is correct in its own repo and breaks a consumer in another, or lands before a
sibling PR it depends on.

> **question [blocking]:** The iOS app still reads `order.total_cents`. Removing it here
> breaks every installed build. Can we deprecate it for a release first? — reviewer-c, api#233

**Check:** does this diff remove or change anything a client uses (fields, arguments, enum
values, response meaning)? Is there a sibling PR that must land first? Deprecate rather than
remove; state the order in the PR description.

---

## 6. A comment is *requested* where the behavior is non-obvious (3/25 — api + web)

Reviewers ask for a comment to be **added** where correct behavior will look like a bug to
the next reader.

> Worth one line here: `retry_count` starts at 1, not 0, because the first attempt counts.
> Someone will "fix" that. — reviewer-b, api#228

**Check:** where in the diff is something correct but surprising? One line there. This is
not a license for bulk commenting.

---

## 7. Comment durability: ticket refs, planning words, open questions (2/25 — api) (comment-check)

Ticket IDs, planning-meeting vocabulary, and open design questions in code comments.

> Could we drop `(ENG-412)` from the comment and keep just the reason? The ticket will
> close; the comment shouldn't rot with it. — reviewer-b, api#228

**Check:** any ticket ID, "previously / used to / no longer" narration, planning vocabulary,
or open question in a comment you added or edited. State the current guarantee only. Leave
other authors' existing comments alone.

---

## 8. Derived metrics: the stand-in is not the thing (2/25 — api, blocking)

> **Blocking:** "active users" counts `last_login_at` in the last 30 days, but SSO sign-ins
> don't update that column. Every SSO customer shows zero active users. — reviewer-a, api#237

**Check:** for any count or metric — is the column you read *the thing itself*, or a
stand-in? List every writer of that column, including legacy paths. Then list who your
filter leaves out and confirm none of them belong in the count.

---

## 9. Client-facing meaning belongs in the schema (2/25 — api)

> These docstrings never reach the API docs. Put the units in the OpenAPI `description`
> so the mobile team can see them. — reviewer-c, api#230

**Check:** for every API field added or edited — is client-relevant meaning (units, format,
nullability) in a code comment instead of the schema description?

---

## 10. Naming and placement (2/25 — api + web)

> `data` tells me nothing. This is the list of overdue invoices — name it that, and it
> probably belongs on the `Invoice` model, not in this view. — reviewer-b, api#241

**Check:** does each new name state its purpose, or only a category? Does it live with the
concept it describes, or with the one view that uses it?

---

## 11. The PR description must say what the diff hides (2/25 — api + web)

> Worth calling out in the description that the "Save" button label changed to "Save
> draft". That's a product change, and it's easy to miss in the diff. — reviewer-d, web#97

**Check:** does the description name every behavior change a skimming reviewer would miss —
a refactor that isn't behavior-preserving, a visible copy change, deferred scope?

---

## 12. Accessibility on new interactive UI (2/25 — web only)

- a loading spinner with no `aria-live` announcement (web#88)
- a custom toggle with no keyboard support (web#101)

**Check:** is every new loading or updating state announced? Does every custom control work
from the keyboard and behave the way its ARIA role promises?

---

## 13. Eager work that should be lazy (2/25 — api + web)

> The serializer fetches a signed thumbnail URL for every item, even when the client never
> asks for it. A 50-item page makes 50 storage calls. — reviewer-a, api#233

**Check:** does a mapper or serializer do I/O? Does per-item work grow with list length? Is
a debounce or memo actually saving work, or just adding delay?

---

## 14. Platform idioms (2/25 — ios + api)

- `reviewer-d`, ios#39: avoid force-unwraps in production code; use `guard let` for early
  exit.
- `reviewer-a`, api#212: a bare `except:` hides real errors; catch the specific exception.

**Check:** iOS — any force-unwrap or nested optional binding where `guard` reads better.
Python — any bare `except` or untyped `dict` crossing a function boundary.

---

## Ruled out

- **Bot findings are mostly not your patterns.** Threads that scan as reviewer feedback but
  are you replying to a bot stay excluded, because agent a already covers that channel.
  Theme 4 is the one exception, for the reason given in the provenance note.
- **Not every reviewer ask survives contact with the code.** On web#95 a reviewer flagged
  a missing cache invalidation; the existing call already covered it by prefix match.
  Checking the claim before acting on it is the habit worth keeping, not the finding.
