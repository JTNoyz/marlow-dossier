# Day-one pitch

> Module 1 · Choose the Right Client and Pitch the Plan

Marlow, commercial onboarding. Your first meeting with the sponsor.

## 1. The problem or the use case

They open new business banking accounts for companies. Right now, getting one account ready for sign-off takes about 11 working days, and most files get sent back to be fixed more than twice before they pass. Marlow wants that to be faster and to stop getting sent back. They are not asking for anything that decides who gets a loan. That stays with a human. They just want the paperwork-and-checks part to run clean.

## 2. How the work is done today

Here's the plain version of how a file gets built today, and why a missing document is practically baked into the way it works.

How a file gets done today (in plain terms):

A relationship manager, like Priya, is handed a new client request. She's the one who builds the whole file. She chases the client for paperwork, she drops documents into the filing system, she writes it up, and when she judges it's ready, she sends it on to compliance for review. Compliance then looks it over, and if something's wrong or missing, they send it back to her to fix. She fixes it, sends it again. That back-and-forth is the 11 days.

Now, here's the thing to notice, and it's the heart of your question: the first time anyone other than Priya checks whether the file is complete is when it reaches compliance. There's no gate before that. The person building the file is also the only person judging that it's done. If she thinks it's ready, it goes.

So why does something as simple as a missing document get missed?

A few plain reasons, and they stack:

There's no single enforced list. Nobody has to tick off "all nine required documents are here" before the file moves. What "complete" means lives in each manager's head and experience. Across 40 files a month and many different managers, memory alone slips. It's not written into the process, so it depends on a human remembering every time.
The documents come from the client, not from Priya. The client's CFO sends things in dribs and drabs. A file can be mostly ready, waiting on one last document, and in a busy week it gets nudged forward or simply loses the thread. The document isn't refused, it just never arrived and nobody flagged the hole.
The person checking is the person who built it. We're all blind to our own gaps. She knows this file inside out, so her eye slides right past the one thing that isn't there. A fresh pair of eyes would catch it, but there isn't one until compliance, and by then it's a formal bounce-back.
It's a production line, not a careful one-off. Around 40 files a month on the desk. At that pace, "good enough, send it, we'll sort the rest" is the natural rhythm. Speed and completeness pull against each other, and right now nothing forces completeness first.
Filing and the file are two different things. A document can physically exist in the system but be sitting under the wrong company name, so from the file's point of view it may as well be missing. That's actually your second-biggest mistake, and it looks a lot like "missing" even though the paper exists.

## 3. A rough system sketch

flowchart TD
    A[Client sends documents<br/>outside Marlow systems] --> B[Priya builds file in Atlas<br/>files documents in Vault]
    B --> S[[Start sanctions check early<br/>Northline runs Screen]]
    S --> GATE

    subgraph GATE[The completeness gate: runs before send, decides nothing]
        direction TB
        C1{All required<br/>documents present?}
        C2{Each document under<br/>the correct company?}
        C3{Sanctions status<br/>= cleared?}
        C4{Related-party conflict<br/>disclosed by a human?}
        C1 -->|yes| C2 -->|yes| C3 -->|yes| C4
    end

    C1 -->|no: list the missing items| FIX
    C2 -->|no: name the misfiled doc| FIX
    C3 -->|hard stop: not cleared| FIX
    C4 -->|no: prompt the person| FIX
    FIX[Back to Priya with the exact gap<br/>fast loop, same desk] --> B

    C4 -->|yes| D[File passes to Compliance]
    D --> E[Elena clears or escalates]
    E --> F[Committee sits<br/>Priya signs]
    F --> G[Ruth writes the minute in Memo]
    G --> H[Sam books the facility in Ledger]

    GATE -.logs where files stall.-> L[(Evidence

## 4. How we will know it works

First-time pass rate at the gate: of files reaching the gate, how many pass with nothing flagged. This should climb as the desk adjusts.
Catches before send ("saves"): how many times the gate flagged a missing or misfiled item that would have become a compliance return. This is your early proof the thing is doing something, before the cycle-time number has moved.
Length of the current clean streak: are you building toward 15, or breaking and restarting.
Time from request to gate-pass: so you can see whether delay is sitting before the gate (you've just moved the bottleneck upstream, which doesn't help) or genuinely shrinking.

This is where measurement earns its keep, because there are at least four ways to hit the numbers and still have failed:

Did total time actually fall, end to end? If the gate just makes files sit longer before they pass, the cycle time won't improve even though returns do. Always measure request-to-pack, not just the bit after the gate.
Did you cherry-pick easy files? Measure across the real mix (opens and increases, the normal variety), not the simple ones. Compare like for like against the 11-day, 2.3-returns baseline.
Did the gate annoy people with false alarms? Track how often it flags a file that was actually fine. If Priya stops trusting it, she routes around it, and then your returns are hiding, not gone. So also count files that skipped the gate.
Did faster mean sloppier? The "four types to zero" is itself the quality guard, but keep an eye that compliance escalations and committee quality didn't quietly get worse.

## 5. What we don't know yet

1. Is a software gate even possible here (most load-bearing)
Digital vs paper. The dossier never says whether Atlas, Vault, Screen, Memo and Ledger are software or partly paper, or how the client's documents arrive (emailed PDF, portal upload, posted paper). The entire "gate that reads the file before send" idea stands or falls on this. If it's paper in a tray, the gate becomes a human checklist instead.
Can a tool actually see the data? Even if it's digital, can anything read what's in Vault and read the live sanctions status out of Screen, or is that eyes-only on a screen? That decides whether the checks are automatic or manual.
Who's allowed to build and host it at desk level. The deal says repeating patterns go to the platform team. So what will that team actually take, and what can sit on the desk? Unknown.
2. What the gate would actually check
The required-document list. Is there a written, agreed list of what a complete file needs, or does it live in each manager's head? And does it differ between a new facility and an increase? You can't build "count the list" without the list.
How the related-company picture is known. Catching wrong-entity filing and related-party conflicts needs a source of truth for which companies are linked and who owns what. Is that discoverable in a system, or is it manual detective work each time (like spotting Lina Ortega's 30% of Ortega Freight)?
The exact sanctions boundary. The letter says returns must go to zero "on the checks the pilot is allowed to perform." What is the pilot allowed to do with Screen, and where's the line it must not cross? That phrase is doing a lot of work and isn't defined for you.
3. Where the 11 days actually go
Stage timestamps don't exist. You have the total (11 days) and the reasons files bounce, but not how the clock splits across RM prep, waiting on the client, compliance, and committee. You're aiming at a target without knowing which stage holds the time.
How much delay is the client, not Marlow. If a big chunk of the 11 days is just waiting for the customer to send paperwork, that's outside your gate's reach and changes what "5 days" even means.
What one return cycle costs. Half a day or three days per bounce? That decides how much the gate can realistically buy back.
4. Will people use it and keep it
Priya's real behaviour. Will she lean on a gate or route around it, and what would make it helpful rather than nagging? Adoption is a fact you don't have yet.
Sam's actual bar. What "fits on four pages" and "two analysts can run it" really require in practice. You know the words, not the threshold.
5. How success gets counted (so it isn't disputed at the end)
The exact start and stop of the cycle-time clock, agreed with Dana.
What precisely counts as one of the four returns, and the real current mix of files, so you're measuring like for like against the baseline.

## 6. The ask

From Dana (sponsor): scope, definitions, and air cover

She's the one paying and judging, so what you need from her is the rules of the game, not the plumbing:

Pin the success definitions. Exact moment the cycle-time clock starts and stops, and exactly what counts as one of the four returns. She's scoring it, so her definition is the only one that matters, and you want it agreed before the November checkpoint, not argued at the end.
Confirm the scope boundary in writing. That she's buying the completeness gate, that the gate decides nothing (consistent with her "not AI for credit" line), and that this is the shape she'll fund. Protects you from a moving target.
A mandate to clear the path. Authority to instrument the desk, to get the platform team to grant access, and to ask the relationship managers to actually use the gate. You can't get digital access or adoption on your own say-so in a two-month window. She can open those doors.
What evidence she'll accept at the 20 November checkpoint, so you build toward the thing she'll actually look at.
From Sam (owner): the systems reality and the handover bar

He runs the desk and has to keep this after you go, so he owns the how it actually works questions:

Digital or paper, and can a tool read it. Are Atlas, Vault, Screen, Memo, Ledger software or partly paper? How do client documents arrive? Can anything read Vault's contents and the Screen status, or is it eyes-only? This is the single most load-bearing answer and it's his world. If he doesn't hold it, he knows who does.
The required-document list. Is there a written, agreed list of what a complete file needs, where it lives, and whether it differs for a new facility versus an increase. Ops owns that standard.
Where the time actually goes, and the committee rhythm. His view of how the 11 days split, and confirmation of where your clock stops (pack ready, before committee sits).
His own acceptance bar. What "fits on four pages" and "two analysts run it without you" really require for him to take ownership. Only he can define what would make him say yes, and that's a pass/fail condition, so get it explicit.
Two analysts for a handover rehearsal at the checkpoint, plus a line to the platform team on what pattern they'd adopt.
From Elena (compliance): what "complete" and "allowed" really mean

She's the one who bounces files, so her bar is literally your target. You need the substance behind each check:

The real definition of each of the four mistakes, in policy terms, so the gate checks the same thing she'd bounce a file for. If the gate's idea of "complete" differs from hers, you'll pass your own gate and still get returns.
The sanctions line you must not cross. What the pilot is allowed to check (surfacing that the status isn't cleared) versus what only she or Northline can do (actually clearing it). That "checks the pilot is allowed to perform" phrase is mostly hers to define, and it's where you could accidentally stray into clearing a check, which is forbidden.
What a related-party disclosure must contain to satisfy policy, so the gate prompts for the right thing rather than a vague flag.
What she'd trust. She explicitly doesn't want drafts sent with the holes hidden. So confirm with her that the gate's job is to surface holes, not paper over them. If she trusts its output, the whole loop speeds up. If she doesn't, she re-checks everything and you've saved nothing.
