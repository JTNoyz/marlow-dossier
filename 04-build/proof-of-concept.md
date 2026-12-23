# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

Replace every blank. Save it with your prompts, your expected answers and the eval grid. Commit message: `Build and test the Harbor harness.`

## What you wrote

- Memo prompt, `04-build/prompts/draft-pack.md`: written by me, or copied from the fallback? Copied from the fallback.
- Expected answers, `04-build/evals/expected/`: how many of the three did you write yourself? None of the three. All three are the fallback answers.
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from: SUBSIDIARY_REVENUE_SHARE = 20, from Rule 2 (a subsidiary above 20% of revenue needs its financials in Vault). RELATED_PARTY_AMOUNT = 250000 and RELATED_PARTY_OWNERSHIP = 30, from Rule 3 (proceeds above $250,000 to a related party are disclosed; a director owning 30% or more of the payee makes it related). Both rules are in `marlow/policy/credit-policy.md`.

## First full eval run

Paste the grid from your first run of `python3 04-build/evals/run_evals.py`.

Run 20261210-120515, 1 run per case. Written by `04-build/evals/run_evals.py`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| kestrel | FAIL | pass | pass | pass | pass | pass | pass | **FAIL** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

1 of 3 cases pass.

## The one failure you fixed

- Case and eval that failed: harbor, the Blockers eval. It expected missing-document and related-party and found neither.
- What was wrong: the prompt, a policy limit, the expected answer, the data, or the access? A policy limit. The three limits in `04-build/harness/find_blockers.py` were blank, so Rules 2 and 3 never ran.
- How you knew, from the run output or the trace: the Why section of the run said "LIMIT NOT SET: RELATED_PARTY_AMOUNT or RELATED_PARTY_OWNERSHIP ... Rule 3 was skipped" and "LIMIT NOT SET: SUBSIDIARY_REVENUE_SHARE ... Rule 2 was skipped".
- The one change you made: set the three limits from `marlow/policy/credit-policy.md`: SUBSIDIARY_REVENUE_SHARE = 20 (Rule 2), RELATED_PARTY_AMOUNT = 250000 and RELATED_PARTY_OWNERSHIP = 30 (Rule 3).
- What happened when you reran every case: not rerun yet. The evals call the model through `claude -p`, which could not reach the model from the session where I made the change. The rerun is still to do in Claude Code.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`
- One sentence in it that Elena would still question, and why: "Ortega Freight: about $600,000, for inbound season freight." Rule 3 says a related-party payment is disclosed with the person, the company and the amount, and "about" is the client's approximation that no system confirms, so the disclosed amount is not yet a real figure.

## Last eval run

The grid is in `04-build/evals/results.md`. How many of the three cases pass? Which one would you not trust yet, and why? 1 of 3 pass (Copperline), on run 20261210-120515, which ran before the limits were set. I would not trust Harbor yet: it failed Blockers, it has not been rerun with the limits, and its related-party amount is an approximation. Each case also ran only once.
