# Handover pack

> Module 6 · Write a Handover Pack the Owner Can Run
> Client Marlow Commercial Banking

## Who takes over

Technical owner: Sam Okonkwo, onboarding operations lead

Domain champion: Priya Shah, relationship manager

Why these two: The engagement letter says Sam "is the named owner if the handover fits on four pages and two analysts can run a file without the relationship manager who built the prototype," and the cast says he "Owns the desk after handover." He also "declined to own a prompt that lives on one person's laptop," so the pack has to meet those conditions. Priya uses the draft and signs everything that goes to committee, so she can tell when an output looks wrong. The cast says she "Will not be the owner after you leave," which rules her out as owner but not as champion. The desk cannot depend on her to run a file.

## Final pack, after testing

# Marlow handover pack: Screen feed

**For:** Sam Okonkwo (technical owner) and Priya Shah (domain champion). Engagement ends Friday 18 December 2026.

**Where it lives:** the repo `JTNoyz/marlow-dossier` on GitHub. The harness, prompts and evals are in `04-build/`. Nothing lives on one person's laptop.

## Part 1: Who does what

| Person | Does | Does not |
|---|---|---|
| **Sam Okonkwo**, onboarding operations lead | Owns the desk after handover, "on the conditions in the engagement letter": the pack fits on four pages, and two analysts can run a file without the relationship manager. Takes any incident the desk can't fix. Turns the draft off the same day (see Off switch). | Own "a prompt that lives on one person's laptop". Book in Ledger before Ruth Pell's minute exists. |
| **Priya Shah**, relationship manager | Uses the draft, spots outputs that look wrong, answers other users' questions. Signs anything that goes to committee. | Own the system after the engagement ends. Set or change a Screen status. |
| **Elena Voss**, compliance | Clears or escalates Screen in Northline. | Accept a draft "with the holes still hidden". |
| **Marlow IT** | Runs the network and pointed the pilot at Northline's v3 feed on go-live day. | *Missing: no named contact in the files.* |
| **Northline** | Operates Screen. Marlow cannot edit a case. | *Missing: no Northline contact in the files.* |

**Off switch:** Sam Okonkwo turns the draft off the same day, without the model agreeing, because the cast says he "Owns the desk after handover." That hour, Priya works her files by hand as she did before the pilot. Nothing she sends depends on the draft.

**Dana's two numbers**, what an alert is measured against, over 15 consecutive files:

1. Median cycle time of 5 days or under. The desk's old median is 11 days.
2. Zero compliance returns for a missing document, a wrong-entity file, an unresolved Screen status, or an undisclosed related party.

## Part 2: Runbook entry

**Name:** False Screen review

**Symptom:** Drafts show Screen "review, case: none" on every file at once, whatever the client.

**How to confirm:**

1. Check the case. A real review names a Northline case, such as NS-4491. "Case: none" means Screen never answered.
2. In the trace, every Screen call gets no answer after 30 seconds. Find the last good call and the first failed one.
3. Draft one file alone as a test. If Screen still doesn't answer, it's confirmed.

**Usual cause:** The pilot can't reach Northline's Screen feed. On go-live day, Northline moved the feed to v3 at midnight on Sunday, and Marlow IT reloaded its firewall rules between Sun 23:30 and Mon 00:30.
*Missing: the incident note says the firewall reload "most likely" caused it, but the fix was pointing the pilot at the v3 feed. Marlow IT still has to confirm the cause.*

**Steps:**

1. Priya holds every affected draft and warns the committee that files may be late.
2. Nobody treats "review, case: none" as clear, and nobody edits a Screen status (`screen-rules.md`).
3. Send Elena the evidence: the first failed call and the case "none". She checks with Northline for a feed change.
4. Ask Marlow IT to check the network and that the pilot points at the current feed.
5. After the fix, draft one file alone. Screen must answer with a real status and a real case.
6. Re-draft every file drafted during the outage.
7. Priya checks the re-drafted queue and confirms it.

**When to stop and call:**

- The test draft still gets no answer: call Marlow IT and Elena.
- Any draft says "clear" when Screen didn't answer, or a false status reached the committee or a client: Sam turns the draft off and tells Dana Ruiz.

**Who takes it next:** Sam Okonkwo owns the incident. Elena takes the Northline side, and Marlow IT the network side.

**What to tell users:** "Screen did not answer. 'Review, case: none' is not a Northline result. Hold these drafts, do not treat them as clear, and wait for the re-draft."
*Missing: when users hear back. The incident note's update time is still "[time]".*

**Open gaps for Sam:**

- The planned change, where the draft says "Screen not reached, no status" and the desk gets an alert, is owned by the departing FDE with the date "[Fri date]". It needs a new owner and a date.
- Asking Marlow IT to check the Northline feed after network maintenance is still a request, not a confirmed step.

## What I kept, and why

Kept: False Screen review

Why: It has already happened for real, on go-live day, across six files. It failed safe: it showed "review" rather than "clear". But it held up Priya's queue and a committee date for half a day. The cause was outside the system, a feed change and a firewall reload, so it can happen again any time.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: Fix today
2. Median cycle time 7 days over 15 files: Log it
3. Elena asks why a file was marked ready: Stop

Where Sam Okonkwo made a different call from mine, or could not:

- Item 1: it couldn't settle the call without knowing whether the draft flagged the misfiled file as a blocker or used it as if it were in place. The pack has no runbook entry for a wrong-entity file.
- Item 3: it knew this was a stop, but couldn't carry it out. The pack said the off switch "isn't filled in anywhere," so it didn't know who turns the draft off or where the trace is.

What I changed in the pack: I named Sam Okonkwo as the off switch, because the cast says he "Owns the desk after handover", and said what Priya does that hour. I added Dana's two numbers so an alert like the 7-day cycle time can be judged, and where the repo lives. The test showed Sam could not act on the "ready for committee" stop without an off switch.

Would they take on the desk with the pack: No
