# The delivery workflow

One ticket, start to finish. Claude does the work in each box. Every box ends at a
**gate**: a summary of what was done, what differed from the plan, and what is still open.
Then it waits for my explicit "yes".

```mermaid
flowchart TD
    A[1. Analyze ticket<br/>Linear + related work + code] -->|gate| B[2a. Plan<br/>phases + acceptance criteria]
    B -->|gate: plan approval| C[2b. Phased build<br/>Developer → QE → Architect agents per phase]
    C -->|gate| D[3. Expert review<br/>Architect / Security / Product]
    D -->|triage + gate| E[4. Commit + draft PR]
    E -->|gate| F[5. CodeRabbit<br/>bot findings triaged]
    F -->|triage + gate| G[6. Hooks audit<br/>Flutter only]
    G -->|triage + gate| H[7. Comment check]
    H -->|triage + gate| I[8. Manual run<br/>behavior table + setup steps]
    I -->|my results + gate| J[9. Android UAT<br/>Claude drives the emulator]
    J -->|all pass| K([Ready for review:<br/>I mark it myself])

    F -.->|before marking ready| P[[finalize-for-pr<br/>4 agents in parallel]]
    P -.-> K
    K -.->|after merges| R[[create-release<br/>notes → bump → PR → CI → merge → alert]]
```

## Where a human signs off

| Point | What I decide |
|---|---|
| Every gate | Whether to move to the next step. Only "yes / go / proceed / next" moves on. Anything else, even silence, stays put. |
| Plan (2a) | The plan is approved by me, not by the agent that wrote it. |
| Triage (3, 5, 6, 7) | Which findings to fix, defer, or skip, by number ("apply C4, T2", "skip P1"). |
| Before any push or PR reply | Claude shows the commit message and PR body first. |
| Manual run (8) | I run the build myself, row by row, against a behavior table Claude prepares. |
| Ready for review | Always mine. No skill ever marks a PR ready. |

## Why it is built this way

**Separate agents for separate jobs.** In the phased build, the Developer, Quality Engineer,
and Architect are three separate agents run in sequence. They are not one session playing
three roles. A review written by the agent that wrote the code is not a review.

**State files make parallel work safe.** Each ticket has a small Markdown state file with
the checklist and short notes. I can run several tickets in parallel sessions, and any
session can answer "where is this ticket?" without re-reading a transcript.

**Comments are checked like code.** A wrong comment breaks no test and fails no CI job, so
it survives until a person reads it. `comment-check` re-reads every comment the diff touched
against the *final* code. It also hunts the comments outside the diff that the change made
false.

**The pre-PR check learns from my own reviews.** `finalize-for-pr` checks the diff against
the feedback human reviewers have actually given me, not a generic checklist. The reference
is built from my PR history (see the [README](../README.md#the-personal-feedback-reference))
and grows as new review comments land.

**Bots are not "clean" until they have spoken.** If CodeRabbit has not reviewed yet, the
step says "waiting on bot review". It never says "no findings", and the orchestrating agent
never writes a substitute review.
