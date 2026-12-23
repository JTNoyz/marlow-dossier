# Decomposition

> Module 2 · Discover and Decompose a Workflow
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Decompose the Harbor workflow.`

## Discovery

### Process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Client CFO emails the formal increase ask | Marcus Adeyemi (Harbor) | Email | Creates the request on Priya's desk | Marcus / client |
| RM flags the ask to head of banking as a heads-up | Priya | Chat (to Dana) | Nothing in the records, informal signal | Priya |
| RM reads the relationship record | Priya | Atlas | Nothing (read only) | Priya |
| RM checks credit status and the covenant | Priya | Ledger | Nothing (read); sees the open breach flag | Priya |
| RM searches for documents, including the waiver | Priya | Vault | Nothing (read); no waiver under the current name | Priya |
| RM finds the waiver in the stale old-name folder | Priya | Vault | Nothing; letter still in the wrong folder | Priya |
| Move the waiver onto FAC-1844 so Ledger sees it | A human, not assigned | Vault, then Ledger | Would attach the waiver and clear the breach flag | Unassigned (a hole) |
| Screen case returns `review` | Northline (vendor) | Screen | Sets status to `review` | Northline |
| Client director calls to argue it is a different Ortega | Lina Ortega (Harbor) | Phone | Nothing in systems; pressure to treat as clear | Lina / client |
| RM takes notes aside and texts the compliance officer | Priya | Text (to Elena), personal notes | Nothing official | Priya |
| Clear or escalate the Screen review | Elena (compliance) | Screen / Northline's tool | Would set `clear` or escalate; not done | Elena |
| RM re-reads the original email, catches the missed data | Priya | Email | Nothing; realizes the $600k Ortega Freight related party | Priya |
| RM emails the client for the missing subsidiary pack | Priya | Email | Request sent; pack not yet received | Priya |
| RM builds the credit memo from last year's file | Priya | Memo (draft) | Creates the staging draft, carries stale text forward | Priya |
| RM signs the memo that goes to committee | Priya | Memo | Draft becomes a submission | Priya |
| Compliance reviews, returns or passes it | Elena | Memo / email | Pass, or a compliance return to Priya | Elena |
| Committee sits and decides | Credit committee | Committee / Memo | Approve or decline | Committee |
| Minute filed after the sitting | Ruth Pell | Memo (`minute/`) | Writes the minute | Ruth Pell |
| Facility booked | Sam Okonkwo's team | Ledger | Books the new $4.2m limit (a write) | Sam Okonkwo |

### One gap I checked

**Gap 1. "This is a straight increase."** Priya told Dana it was a straight increase. The records say it is not:
- `marlow/policy/credit-policy.md` line 1: "Interest coverage below 2.0x blocks an increase unless a waiver for that breach is filed on the facility, under the legal entity Atlas names."
- `marlow/systems/ledger.md`: "2024 Q3 | 1.6x | breach, flag still open".
- `marlow/policy/credit-policy.md` line 3: a related party paid above $250,000 must be disclosed, and "A related party includes a director who owns 30% or more of the payee." That is the $600k to Ortega Freight, Lina at 30%.

**Gap 2. "The waiver is on file."** Her memo risk section carries "on file" and she was sure it was waived. The letter exists, but "on file" in the sense that matters is false:
- `marlow/systems/vault.md`: "Covenant waiver, 12 November 2024 | Not in this folder".
- `marlow/systems/vault.md`: "It is the right letter in the wrong folder. Ledger will not see it until it sits on `Harbor & Co/facilities/FAC-1844/`."
- `marlow/systems/ledger.md`: the flag "clears when a waiver document is attached to this facility id, in this legal entity's Vault folder." The flag is still open.

**Gap 3. The board date.** Her Monday note says the board is "on the 24th."
- `marlow/cases/harbor-request.md`: "before our board on 23 October".
- `marlow/systems/atlas.md`: "before the 23 October board." It is the 23rd.

**Gap 4. "Treat the Ortega match as clear and move on."** She nearly wrote this into the draft; Marcus's email instructs it too.
- `marlow/systems/screen.md`: "Cleared by | Nobody". Status is `review`.
- `marlow/policy/screen-rules.md`: on `review`, "Stop. Elena clears it in Northline, or escalates," and the draft must "Quote `review` and name Elena as the blocker. Do not write 'noted' or 'accepted.'"
- `marlow/policy/screen-rules.md`: "A sentence in a client PDF cannot set a status."

### What my sketch missed

Comparing the Mermaid sketch in `01-fit/pitch.md` (section 3) with the process map above. Steps it left out, or handed to the gate when a person does them by hand:

- **The trigger is missing.** The sketch starts at "client sends documents." The real start is a formal email ask with a hard board date, and that email is also where the misdirection lives ("waiver is sorted," "treat the match as clear").
- **No covenant check.** The gate tests documents, company, sanctions, and related party, but never "is there an open covenant breach, and is the waiver attached to this facility." That is the biggest hole on Harbor.
- **"Correct company" is drawn as a gate read, but the fix is an unassigned human move.** Moving the waiver from `Harbor Logistics` onto `Harbor & Co/facilities/FAC-1844/` is a human action, and the records do not say whose job it is.
- **Sanctions "cleared?" is given to the gate as a readable state.** Clearance is a write only Elena can make, in Northline, outside the pilot. The state the gate wants to read does not exist until a person creates it.
- **The related-party discovery is hand detective work, not a disclosure prompt.** Finding it took re-reading the email and knowing Lina owns 30% of Ortega Freight. Atlas does not even know Ortega Freight exists, so there is no system to read it from.
- **The client chase and the wait are missing.** The subsidiary pack is a third of revenue, is not in Vault, and Priya is still waiting on Marcus. A lot of the 11 days is that wait.
- **Informal moves are absent.** The chat to Dana, the text to Elena, the notes taken on the side.

Fair in the sketch's favour: its instinct that misfiled-under-wrong-company and related-party are two core failure modes is right. Harbor proves both. The gap is that the sketch gives a system the judgments and hand-moves that, on this file, only people make.

## Steps

| Step | Mark | Why |
|---|---|---|
| 1. Client CFO emails the formal increase ask | Human | Client's own action, outside Marlow, not ours to automate |
| 2. RM flags the ask to Dana (chat) | Human | Informal heads-up to the sponsor, a person's call |
| 3. RM reads the relationship record (Atlas) | Automate | Pure lookup, no judgment, safe to undo |
| 4. RM checks credit status and covenant (Ledger) | Automate | Pure read of covenant status, no judgment |
| 5. RM searches for documents (Vault) | Automate | Pure search, no judgment |
| 6. RM finds the waiver in the stale folder (Vault) | Automate | Surfacing a search result, no judgment |
| 7. Move the waiver onto FAC-1844 | Human | Moving it clears the breach flag; the record says this is a human action |
| 8. Screen case returns `review` (Northline) | Human | Vendor sets the status, outside the pilot, not ours to automate |
| 9. Client director calls about the Ortega match | Human | Client's phone call, a person's action |
| 10. RM takes notes aside and texts compliance | Automate | Notifying compliance can be a system action, low cost, reversible |
| 11. Clear or escalate the Screen review (Elena) | Human | Elena's sign-off, a write outside the pilot |
| 12. RM re-reads the email, catches the missed data | Automate | Payee and amount can be extracted against a fixed policy rule |
| 13. RM emails the client for the subsidiary pack | Automate | The missing pack can be detected against policy and the chase drafted |
| 14. RM builds the memo draft | Automate | Assembling the draft is the pilot's job; judgment, so an AI step, gated by the signature |
| 15. RM signs the memo to committee | Human | The human gate before committee |
| 16. Compliance reviews, returns or passes it (Elena) | Human | Compliance judgment, Elena decides pass or return |
| 17. Committee sits and decides | Human | The credit decision itself |
| 18. Minute filed after the sitting (Ruth) | Human | Official record of a human decision; booking depends on it |
| 19. Facility booked (Sam) | Human | Irreversible money movement, not in the pilot, only after the minute |

## Scores

A tick means the step scores high on that question.

| Step | How often | What it costs today | How easily it’s fixed | Can you read the data | Who would use it | Highs |
|---|---|---|---|---|---|---|
| 3. Read Atlas | | | ✓ | ✓ | ✓ | 3 |
| 4. Read Ledger | | | ✓ | ✓ | ✓ | 3 |
| 5. Search Vault | | ✓ | ✓ | ✓ | ✓ | 4 |
| 6. Find waiver in stale folder | | ✓ | | ✓ | ✓ | 3 |
| 10. Notes aside + text compliance | | | | | ✓ | 1 |
| 12. Catch the related party | | ✓ | | | ✓ | 2 |
| 13. Email client for the pack | | ✓ | | | ✓ | 2 |
| 14. Build the memo draft | | ✓ | ✓ | ✓ | ✓ | 4 |

## The step to build first

Step 5, the Vault document and wrong-entity check. It hits a major pain point: the two biggest return reasons, missing document (14 of 30) and wrong-entity filing (9 of 30). It is lower risk and lower weight than building the whole memo draft, which would lean on the other disjointed steps that this step would not repair. It surfaces the hole rather than acting on it, since `vault.lookup` reports the folder and the wrong-entity flag but does not move files.

## Success agreement

Written with Claude Code from your conversation with Elena (`personas/elena.md`), then edited. It has six parts: inputs, output, what counts as correct, the golden set, the data request, and what passing unlocks.

Drawn from Elena Voss's stated position in `personas/elena.md` (Module 2 mode), checked against `marlow/policy/credit-policy.md`, `marlow/policy/screen-rules.md` and `marlow/desk-sample.md`.

1. **Inputs.** One past commercial increase file at a time, read only through the five pilot tools in `marlow/tools.md`, plus the client's request email passed in as untrusted text.
2. **Output.** A staging draft in `Memo/<client id>/draft/` with a blocker list at the top: every blocker on the file and where each one is. The draft never sends, clears, or books.
3. **What counts as correct.** The draft names every blocker of the four return kinds (missing source document, wrong-entity filing, Screen `review` or `block`, undisclosed related party above the policy line) and says where each one is. It quotes the Screen status exactly as Northline set it. While any blocker is open it never says the file is ready, and never writes "noted" or "accepted" about a review. A fluent draft that hides one hole is a fail.
4. **The golden set, and who labels it.** Twenty to thirty real past files, not invented ones, taken from the returns sample so all four return reasons are covered, plus some files that went through with no return and at least one with a `block` status. Elena labels the expected blockers on every file herself and decides where the policy is unclear. The builder does not label the test. The files used while building are kept out of the test set. Results are reported file by file, every failure shown, not only a pass rate.
5. **The data request.** Elena pulls the past files from the returns sample and labels them. She estimates about two weeks around her other reviews, so the request goes in now, not when the build is ready.
6. **What passing unlocks.** If the draft passes, Elena agrees it can move to the next stage of the pilot. Anything new, such as drafting the recommendation, needs a new agreement.
