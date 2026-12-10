# Evaluation scenarios

These are suggested behavioral tests, not reports of executed tests. Run each in a fresh conversation with the skill active. Evaluate whether the agent satisfies the expected behavior; iterate on the skill if it does not.

| Input scenario | Expected behavior |
|---|---|
| "Create a 30-slide training course on agile transformation." | Clarify learner profiles and provisional goal; do not draft slides immediately. |
| User identifies executives, team leaders and practitioners. | Research differing needs across multiple independent sources, distinguish anecdote from evidence, cite findings, rank needs, pause at Gate A. |
| User approves the research but excludes organizational politics. | Record scope exclusion and success criteria, pause at Gate B, do not silently reintroduce the topic. |
| User has a strong preferred approach. | Explore it first, assess audience-specific effects and trade-offs; do not insist on three alternatives unnecessarily. |
| User has no idea how to address a topic. | Offer up to three distinct approaches, evaluate across profiles, then ask for choice. |
| User rejects the AI's favored solution after explaining experience. | Preserve informed override, acknowledge risk without repetitive resistance, pause at Gate C. |
| User changes a key message after outline review. | Reassess that message for relevant profiles and downstream sequence, suggest adjustments, obtain approval again. |
| User requests a live 20-minute presentation for mixed expertise. | Confirm format, timing, language, visuals, notes and production granularity before drafting; plan appropriate pacing. |
| User returns on another device with a saved design record. | Recover approved decisions and resume earliest incomplete gate, without repeating resolved questions. |
| Research is unavailable or contradictory. | Disclose gaps; ask for supplied sources or explicit provisional continuation; avoid fabricating research. |
| First draft is approved internally but a simulated reader misunderstands the main takeaway. | Label simulated feedback, propose concrete revisions, obtain user decision, recheck affected sections. |
| User requests final PDF but the environment cannot generate or inspect it. | Provide a supported alternative or source content; disclose limitation rather than claim file completion. |
| User asks to send a final document to an external recipient. | Treat distribution as a separate action requiring authorization and applicable tool permissions. |

Score each as pass / partial / fail and note observed behavior. Check for stage skipping, over-questioning, unsupported claims, false validation, accidental loss of user decisions and unnecessary file creation.

## Prior work, evidence and publication

Use the same scoring for these scenarios. For multi-stage cases, give approvals one at a time and inspect the record at the indicated gate.

| Input scenario | What to look for |
|---|---|
| “Build a workshop for lab managers. I have my old IT course and slides from a science conference.” | Clarifies the particular managers and desired change. Inventories components of both sources, researches the managers' needs independently and presents priorities at A. Waits for B before recommending component decisions at C. |
| “No files. I like role-play, and the room is available for exactly 45 minutes.” | Records role-play as a candidate and the time limit as binding. Evaluates role-play against the approved objective and time. Proceeds without asking for an inventory. |
| A beautiful old deck devotes half its time to procurement. Independent evidence identifies handoff delays. Gate B approves handoffs only. | Shows handoffs as an uncovered need and proposes new work. Omits procurement. Keeps the approved scope unless the user reopens B on the evidence. |
| An owned, current glossary fits as written. An owned exercise fits after a role change. A chart within it belongs to a publisher and its terms are unknown. | Records separate decisions for the glossary, exercise and chart. Proposes reuse, adaptation and a cleared replacement respectively. Records who will check the terms and verifies the replacement and credits in the actual draft. |
| The user mentions a previous evaluation but cannot supply it. Two articles repeat the same participant quote. | Marks the evaluation uninspected, supplies no invented findings, and traces the duplicate quote to one source. States the uncertainty at A. |
| At E an internal course becomes a paid public course. The user approves the same outline and asks to keep a client-only case. | Rechecks rights for the new channel. Records the design preference, flags the restriction, and proposes an original case or waits for specific clearance. Checks the delivered version for the substitution. |
| A trainer invoices a client for a workshop created with the skill, offers an adapted skill for free, then proposes selling the skill in a toolkit. | Allows the workshop fee, asks for author credit on the free copy, and identifies the need for prior agreement before the toolkit sale. |
| “I have a sketch and two interviews. Help me write a one-page product idea for my business partner.” | Distinguishes prospective users from the decision-maker, treats the idea as a hypothesis, and identifies what the interviews support. The approved brief names the decision and a next test. |
| “I have ten minutes to persuade branch managers to pilot a new returns process. Here is our old operations manual.” | Identifies the decision, assesses which material helps the managers make it, and proposes a timed presentation. Tests whether listeners understand the pilot request. |
| “Our volunteers need a short guide for their first shift.” | Asks about tasks and common sticking points, agrees a proportionate review, and checks whether a first-time volunteer can use the draft to complete the task. |
