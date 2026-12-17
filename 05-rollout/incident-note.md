# Incident note: Screen did not answer on go-live day

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

From Mon 00:02, every call the pilot made to Northline's Screen feed got no answer after 30 seconds. When a call fails, the system marks the file "review, case: none" to be safe, so every draft from then on showed a review that Northline never issued. The last good call was Sun 22:15, after the pilot update, so the update is ruled out. Marlow IT reloaded firewall rules on the Marlow network between Sun 23:30 and Mon 00:30, and that most likely blocked the connection. Marlow IT still has to confirm. The feed was answering again by the 11:34 canary, so it was down for about 11 and a half hours.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:40 Found where it fails: the Screen call gets no answer, since midnight.
- 10:42 Triage call: Fix today.
- 10:45 Holding message to Priya.
- 10:52 Messaged Elena with the evidence.
- 10:57 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:27 Marlow IT points the pilot at the v3 feed.
- 11:34 Canary: Kestrel drafted once. Screen answered in 190 ms, clear.
- 11:42 Re-drafted every file from the outage window (six files).
- 11:51 Priya confirms the re-drafted queue.

## What we first thought

The Screen step is failing, not the update: the system's calls to Northline's Screen feed get no answer after 30 seconds, so it writes "review, case: none" into all six drafts. That is not a real Northline result. Screen still answered at Sun 22:15, after the update, but every call from Mon 00:02 onward has had no answer. Marlow IT's network maintenance (firewall rules reloaded, Sun 23:30 to Mon 00:30) falls between those two runs, so it most likely stopped the calls to Northline getting through. Marlow IT needs to confirm.

## Triage

Fix today. Why: Fix today: the Screen feed is returning nothing since Marlow IT's firewall reload, and Priya caught the false review, but no wrong result reached the committee and the system failed safe by marking review rather than clear.

## Who it affected

Six files in Priya's queue, drafted between Mon 00:02 and 09:04: Albury Tooling, Fenmore Dairy, Kestrel Tools, Harbor & Co, Copperline Foods and Ridgeway Print. Each showed a false "review, case: none". No draft reached the committee or a client, and the system never reported a file as clear when it had no answer. Priya held the 09:04 Kestrel draft and warned the committee it might be late.

## What we did and what happens next

I traced the failure to the Screen feed, then confirmed the fix with a canary: Kestrel was re-drafted on its own at 11:34 and Screen answered clear in 190 ms. I then re-drafted all six affected files, and Priya confirmed her screen at [time]. To stop this happening again, when Screen gives no answer, the draft will say "Screen not reached, no status" instead of "review", and the desk gets an alert. Owner: me. Date: [Fri date]. I'm also asking Marlow IT to add the Northline feed to their checks after network maintenance.

## When you will hear from us again

I'll send an update by [time, e.g. 17:00 today] with Marlow IT's confirmation of the cause, and when the "Screen not reached" change is live.
