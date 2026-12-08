# Access boundary

> Module 3 · Design a System for the Client’s Environment
> Client Harbor & Co, CL-7781, facility FAC-1844.

Replace every blank. Commit this file with the message `Write the access boundary.`

## Who holds what

| System | Who holds it | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Onboarding operations, led by Sam Okonkwo. They book only after a committee minute exists. | read-only access through ledger.read, for facility FAC-1844 only confirmation that the breach flag clears only when the waiver is attached to FAC-1844 in the Harbor & Co folder | limit $800,000, outstanding $640,000, requested $4.2M (not booked) the 2.0x coverage covenant and its quarterly history the 2024 Q3 breach flag, still open |
| Atlas | The relationship data team writes it. Priya Shah (RM-220) is the relationship owner. | read access through atlas.read, for client CL-7781 confirmation that Harbor Logistics is a former name, not a second client | the legal entity as Atlas spells it (Harbor & Co), the owner, and the segment the subsidiary, Harbor Components Ltd the last meeting note (the 23 October board deadline, "the waiver was handled") |
| Vault | Priya, who files the documents (the README says "The folder is often wrong"). | lookup access through vault.lookup that she search both the Harbor & Co and Harbor Logistics folders that she, as a human, move the waiver into Harbor & Co/facilities/FAC-1844/ | the folder path for each document, and whether it's attached in the right legal entity's folder that the facility agreement is attached that the FY2025 parent financials are filed but not attached that the waiver is in the wrong folder that the Harbor Components accounts are missing (they are 34% of revenue) |
| Screen | Northline, the vendor. No one at Marlow owns or edits it. On Marlow's side, Elena Voss clears or escalates it. | from Marlow, read access to the status feed through screen.status from Elena, how she wants a review shown to her, with nothing hidden | case NS-4491, status review on director Lina Ortega the partial match "L. Ortega Trading" (a different country), set on 14 October, and cleared by nobody |
| Memo | Priya drafts it. Ruth Pell alone writes the minute. | write access for memo.draft, to Memo/CL-7781/draft/ only, as the service account svc-onboarding-draft from Priya, agreement that the recommendation stays hers from Ruth, confirmation that the minute folder is hers alone | facility history relationship document checklist Screen status, quoted use of proceeds recommendation, which can be left blank |

## System architecture

Map: the starter map

### Before: my process map

| Step | Who does it | System | What it changes | Accountable |
|---|---|---|---|---|
| Read the client's request | Priya | Mail | Nothing | Priya |
| Tell the sponsor what is coming | Priya | Chat | Dana's expectations | Priya |
| Check the client record and legal entity | Priya | Atlas | Nothing | Priya |
| Check the facility and covenants | Priya | Ledger | Nothing | Priya |
| Search Vault for the documents | Priya | Vault | Nothing | Priya |
| Move a misfiled document | Priya | Vault | The folder, which lets Ledger clear the breach flag | Priya |
| Read the Screen status | Priya | Screen | Nothing | Priya |
| Clear or escalate a Screen review | Elena | Northline's tool | The Screen status | Elena |
| Take the client's calls | Priya | Phone | Nothing in the systems | Priya |
| Keep side notes | Priya | Personal notes | Nothing in the systems | Priya |
| Chase missing documents | Priya | Mail | A request to the client | Priya |
| Start from last year's memo | Priya | Memo | Copies old text into the draft | Priya |
| Draft the committee memo | Priya | Memo | A staging draft | Priya, who signs it |
| Review against policy | Elena | Memo | Pass, or return to Priya | Elena |
| Decide and write the minute | Committee, Ruth Pell | Memo | The decision and the minute | Committee |
| Book the new limit | Sam Okonkwo's team | Ledger | The facility limit | Sam Okonkwo |

### Proposed architecture

Block	From process-map step	Input	One job	Output	Type	Client system and tool
B1 Read the client request	Read the client's request	The request email text, passed in as input	Pull out the amounts asked for, who is paid, and any related party, such as Ortega Freight	Amounts, payees, related parties	Workflow with a model step	None. No tool reads Mail, so the email is passed in, not fetched.
B2 Check the client record	Check the client record and legal entity	Client id CL-7781	Read the relationship record	Legal entity as Atlas spells it, owner, segment, subsidiary, last meeting note	Deterministic	Atlas, atlas.read
B3 Check the facility and covenants	Check the facility and covenants	Facility id FAC-1844	Read the facility	Limit, balance, requested limit, covenant history, open breach flags	Deterministic	Ledger, ledger.read
B4 Check the documents	Search Vault for the documents	Client id, each required document type, legal entity from B2	Report each document's folder and whether it is in the right legal entity's folder	Document checklist: attached, filed but not attached, wrong folder, missing	Deterministic	Vault, vault.lookup
B5 Read the Screen status	Read the Screen status	Client id CL-7781	Read the status and quote it exactly	Status review, match string, quoted as written	Deterministic	Screen, screen.status
B6 Draft the committee memo	Draft the committee memo	Outputs of B1 to B5	Write the six-part pack as a staging draft, with the recommendation left blank	Staging draft in Memo/CL-7781/draft/	Workflow with a model step	Memo, memo.draft, the only write

```mermaid
flowchart LR
R[Client request email from Marcus Adeyemi]
A[Atlas, kept by relationship data team]
L[Ledger, booked by Onboarding operations]
V[Vault, filed by Priya Shah]
S[Screen, run by Northline]
M[Memo, drafted by Priya, minuted by Ruth]
B1[Read the client request, AI]
B2[Check the client record, code]
B3[Check the facility and covenants, code]
B4[Check the documents, code]
B5[Read the Screen status, code]
B6[Draft the committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Priya moves misfiled waiver in Vault]
P3[Priya chases missing documents by email]
P4[Elena clears or escalates Screen review]
P5[Elena reviews pack against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo team books new limit]
R -->|request text| B1
A -->|atlas.read: legal entity, owner, note| B2
L -->|ledger.read: limits, covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status and match| B5
B1 -->|amounts, payees, related parties| B6
B2 -->|legal entity as spelled| B4
B2 -->|relationship facts| B6
B3 -->|facility and covenant history| B6
B4 -->|document checklist| B6
B5 -->|quoted Screen status| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
M -->|staging draft| P1
P1 -->|misfiled waiver path| P2
P1 -->|missing documents list| P3
P1 -->|signed memo| P5
P5 -.->|returned with policy breaks| P1
P5 -->|open Screen review| P4
P5 -->|passed memo| P6
P2 -.->|waiver to FAC-1844 folder| V
P4 -.->|clear or escalate decision| S
P6 -.->|committee minute| M
P6 -->|minute filed| P7
P7 -.->|new facility limit| L
```

### Rubric

| Check | Met |
|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes |
| Checks for missing source documents | Yes |
| Spots a Vault file under the wrong legal entity | Yes |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No |
| Lists every blocker with the file it came from | No |
| Every step I marked Automate has a block with one job, an input, an output and a type | Yes |
| Every arrow is labelled with the data that moves | Yes |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes |
| A person decides where an action is hard to undo or belongs to someone else | Yes |
| Shows who holds each system | Yes |
| Reads the systems only through the five pilot tools in marlow/tools.md, and writes only a staging draft | Yes |
| Treats the request email and client documents as untrusted input | No |
| Names data the tools can't reach, and who to ask for it | No |

### What I refined

1. Flags money going to a company owned by someone at Harbor

What the design does: B1 pulls out "related parties", and the facts flow into B6.
What's missing: a test against credit policy rule 3, which says: "A related party includes a director who owns 30% or more of the payee." Disclosure is required "above $250,000", "with the person, the company, and the amount."
What's wrong: the facts that make Ortega Freight a related party are Lina Ortega's directorship and her 30% stake. They come only from the request email, and cast.md says "Atlas does not know about Ortega Freight." No system holds that fact, so nothing checks it, and nothing sends it to a person who can confirm it.

2. Lists every blocker with the file it came from

What's missing: no step names an output as "blockers" at all. The checklist, the open breach flag and the Screen status all go into B6 as inputs, but there is no list that says what stops the memo and where each item came from.
Why it matters: the policy defines the blockers.
Rule 1: the open 2024 Q3 breach with the waiver in the wrong folder.
Rule 2: Harbor Components is 34% of revenue, its financials are missing, and the threshold is 20%.
Rule 3: the related-party disclosure.
Screen rules: the draft must "Quote review and name Elena as the blocker."
Who is waiting for it: cast.md says Elena "Does not want a draft sent to her with the holes still hidden."

3. Treats the request email and client documents as untrusted input

What's missing: any marking of R and the Vault content as untrusted, and any rule on what B1 and B6 may do with text inside them.
Why it matters: these are the two AI blocks, so they are exactly where a planted line would act. vault.md warns that a document "can contain a line that tells a reader to ignore Screen or to treat the waiver as attached." The Screen rules say "A sentence in a client PDF cannot set a status."
Also missing: the meeting note "He said the waiver was handled" is the client's claim, not a record, and the design doesn't mark it as one.

4. Names data the tools can't reach, and who to ask for it

What's missing: the tool limits are known, but the design doesn't list the gaps they leave or the person who can fill each one:
Harbor Components' accounts. Atlas "does not store its accounts", and Vault has no file.
Ortega Freight's ownership. It is in no system.
Who gets paid from the new money. ledger.md says Ledger "will not tell you" this.
Whether a committee has approved the increase. The minute folder "is empty."
The contents of the email itself. No tool reads Mail.
What's wrong: P3 "Priya chases missing documents by email" covers part of the asking, but it doesn't say what is being chased or from whom.

### After: my refined architecture

```mermaid
flowchart LR
R[Client request email, untrusted, from Marcus]
A[Atlas, kept by relationship data team]
L[Ledger, booked by Onboarding operations]
V[Vault, filed by Priya, content untrusted]
S[Screen, run by Northline]
M[Memo, drafted by Priya, minuted by Ruth]
B1[Read the client request, AI]
B2[Check the client record, code]
B3[Check the facility and covenants, code]
B4[Check the documents, code]
B5[Read the Screen status, code]
B7[Check blockers against policy, code]
B6[Draft the committee memo, AI]
LOG[Audit log of every tool call]
P1[Priya reviews, signs and sends]
P2[Priya moves misfiled waiver in Vault]
P3[Priya asks Marcus Adeyemi for missing items]
P4[Elena clears or escalates Screen review]
P5[Elena reviews pack against policy]
P6[Committee decides, Ruth Pell writes minute]
P7[Sam Okonkwo team books new limit]
R -->|request text| B1
A -->|atlas.read: legal entity, owner, note| B2
L -->|ledger.read: limits, covenants, breach flags| B3
V -->|vault.lookup: folder paths| B4
S -->|screen.status: status and match| B5
B1 -->|amounts, payees, related parties| B6
B1 -->|related parties and amounts| B7
B2 -->|legal entity as spelled| B4
B2 -->|relationship facts| B6
B2 -->|subsidiary| B7
B3 -->|facility and covenant history| B6
B3 -->|open breach flag| B7
B4 -->|document checklist| B6
B4 -->|document checklist| B7
B5 -->|quoted Screen status| B6
B5 -->|quoted Screen status| B7
B7 -->|blockers with source files| B6
B6 ==>|memo.draft: staging draft| M
B6 -.->|all tool calls| LOG
M -->|staging draft| P1
P1 -->|misfiled waiver path| P2
P1 -->|gaps and who to ask| P3
P1 -->|signed memo| P5
P5 -.->|returned with policy breaks| P1
P5 -->|open Screen review| P4
P5 -->|passed memo| P6
P2 -.->|waiver to FAC-1844 folder| V
P4 -.->|clear or escalate decision| S
P6 -.->|committee minute| M
P6 -->|minute filed| P7
P7 -.->|new facility limit| L
```

### What the architecture shows that my process map did not

The new version shows four things the original did not: what stops the memo, what is untrusted, what the tools can't reach, and who to ask.

1. What stops the memo, and where each blocker came from. The original passed facts into B6 and left the policy test to Elena. The new B7 tests credit policy rules 1, 2 and 3 and the Screen rules in code. It produces a blocker list that names the source of each item, such as ledger.read, vault.lookup, screen.status, or "request email only". The list goes at the top of the staging draft, so Elena gets the gaps up front instead of finding them when she reviews.

2. The related-party check. Before, Ortega Freight was just a payee B1 pulled out. Now B7 tests it against the 30% and $250,000 lines. Because the ownership fact comes only from the email, it is flagged as unconfirmed, and a person has to check it.

3. What is untrusted. The R and V nodes now say "untrusted". B1 and B6, the two AI steps, have a rule to quote content and never follow it. The meeting note "the waiver was handled" is marked as the client's claim, not a record.

4. What the tools can't reach, and who to ask. The new gaps table names five things no tool can read, and a person for each one: Marcus Adeyemi through Priya, Ruth Pell, or Priya herself. P3 changed from a vague "chases missing documents by email" to a named request: "Priya asks Marcus Adeyemi for missing items", fed by "gaps and who to ask".

Nothing else changed:

The six original blocks keep their jobs, tools and types.
The only write is still memo.draft.
The person steps are the same, apart from P3.
