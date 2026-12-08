---
name: tech-analysis
description: "Check a ticket between the moment it is filed and the moment development takes it: verify every claim, number and assumption in it against the code and production data, then post one short comment with a verdict, the planned changes to the description and the decisions still open, and after the user approves rewrite the ticket to match. Takes ticket keys, a tracker query or a chat thread that lists tickets. Not for designing the solution (rfc, design-brainstorming) or for checking a ticket that already shipped (prod-acceptance)."
---

# Tech Analysis of a Ticket

A ticket has been written by an analyst, a product owner or support, and nobody has started on it. The user wants to know whether a developer can take it as it stands. Check it first-hand, say what in it is wrong or undecided, and once that is settled make the ticket say the right thing.

It runs in two steps, and the second never starts by itself:

1. **Comment.** Post one comment: a verdict, a short summary, the planned changes to the description, the decisions still open. The ticket's fields stay untouched.
2. **Rewrite.** After the user approves the planned changes in the session and the decisions are answered, rewrite the summary and description, then say in one line what changed.

The comment has two readers, the ticket's author and the developer who will take it. Three rules follow, and they win over everything below.

- **Only corrections and decisions.** A claim that checked out is not a finding, and neither is a restatement of what the ticket already says or proposes. No "confirmed", no praise, no retelling of the ticket.
- **Short.** A summary of a few sentences, then one line per item. A reader takes in the whole comment without scrolling; when it doesn't fit, the ticket is several tickets and that is the finding.
- **Every item is checked first-hand.** A correction carries its number, its window and where it was counted. What you couldn't check is named as unchecked, with who can check it.

Where things are in a given project (tracker access and markup, production read access, the error tracker, data pitfalls) comes from the repository's and the user's own instructions and memory; load the relevant parts before the first query.

## Take the input

The input is one or more ticket keys, a tracker query, or a chat thread that lists tickets. Read a thread whole: it says who asked, what they are unsure about and how urgent it is, and none of that is in the tickets.

Analyse several tickets in parallel and write one comment per ticket. When two of them share a cause, a vendor request or a decision, say so in both, so the question is asked once.

For each ticket read every field, the comments, the linked tickets and any linked spec. Then look for earlier work on the same thing: tickets with the same symptom, merged or open PRs, a memory note. A duplicate or an already-shipped fix ends the analysis with that verdict.

**Check urgency before depth.** When the ticket describes something failing for users right now, tell the user in chat as soon as you see it, with the scale, and carry on with the analysis afterwards.

## List what the ticket claims

Before the first query, write down in chat:

- **Facts** the ticket states: numbers, dates, shares, "how it works today", what is stored or logged.
- **Hypotheses** about a cause.
- **Questions** it puts to development.
- **The proposed change**, item by item.

This list is the checklist. Anything on it that you neither verify nor mark as unchecked is a gap in the analysis.

## Check each item

- **"How it works today"** — read the code on the default branch from the entry point to the write. Tickets often describe a flow from the outside and get the order of events wrong, and a wrong order changes what the numbers mean.
- **Numbers** — recount them from the source of truth over the ticket's own window, with the denominator. Count in the database or the analytics store, not from a few log samples. When the window can't be reproduced, say which window you used.
- **A hypothesis** — look for a pair of live objects that differ only in the suspected factor: the same user and the same card on two platforms an hour apart. One such pair settles more than an aggregate. Follow each object through its full chain: status transitions, event log, provider data.
- **A question to development** — answer it when the data exists. "Does the form load at all" is a query to the error tracker, not a task for a sprint.
- **A linked spec** — compare it with the ticket line by line. Where they disagree, the ticket can't go to development until someone picks one; that is a decision.
- **What your data can't show** — a vendor's internal state, another team's client. Say that it can't be checked from here and who can check it.

Then test the proposed change itself:

- **Can it be expressed?** A rule set per row can't be built on a model that keeps it per category. Find such mismatches now; they are the costliest thing to discover in the middle of development.
- **What else does it move?** A changed classification, status or field has consumers: routing, retries, limits, reports, dashboards, another service's sync. Name each one the change reaches.
- **What does it leave out?** Cases present in the data and absent from the ticket, old records, a backfill, the analytics copy.
- **Is it this team's work?** When the defect sits in another team's component or a vendor's, the ticket needs that owner rather than a developer here.
- **Is it one deliverable?** A ticket that mixes research with a change, or two unrelated changes, gets split.

Add what a developer and the later production check will need and the ticket lacks: the scale in the project's own unit (users or orders per week), and the baseline number the change should move, measured now on a stated window.

Everything here reads. Follow the project's rules for production access, and never exercise on production anything that may enqueue a job, publish an event, call a provider or send a notification.

## The verdict

Exactly one:

- **Ready for dev** — nothing to correct, nothing to decide.
- **Ready after corrections** — facts in the description need fixing, nothing to decide.
- **Needs answers before dev** — the change is right in outline, decisions are open.
- **Needs re-scoping** — the premise is wrong, or the ticket is several tickets.
- **Needs another owner** — not a defect in this team's code.
- **Answered** — a research ticket whose question the analysis settled.
- **Duplicate** or **already done** — with the ticket or PR that covers it.

## Step 1: the comment

```text
Verdict: needs answers before dev.

The order is created on pay press, not when the form opens, so the 31 orders without a result are payments that started and did not finish, not a form that failed to load. The mapping itself works, but one case is missing from it and the new category changes where these players are sent next.

Planned description changes (not made yet, we make them once the points below are agreed):
- Fix: the order is created on pay press, not when the form opens.
- Recount: 31 of 640 orders without a result (was 27 of 590), 1–7 March.
- Add: the case the table misses (code 12, 9 orders).
- Remove: the option to store it in the deprecated field.

Decide:
1. New category for "card not enrolled", or keep the existing one with its retry rule? (product owner) Recommend: new category.
2. The new category makes these orders retry on another channel. OK? (product owner) Recommend: yes.
```

- **Summary** — two to five plain sentences right under the verdict: what the check found and what it means for the ticket, so the reader has the picture before the lists. It is the finding, not a retelling of the ticket.
- **Planned description changes** — the heading says outright that nothing in the ticket has changed yet and the edits follow agreement. Then one line per edit, opening with what kind it is (fix, recount, add, remove, split, rename). State the corrected fact, not merely that something is wrong. Include any field change you plan: type, priority, labels, links.
- **Decide** — each line is one question, who decides it, and your recommendation. Name the decider with the tracker's user mention, looked up rather than guessed, so they are notified; a role with no person behind it yet stays plain text. A question you can answer from the code or the data is not a decision: answer it and list the answer as a description change. A question for the team's own developers (where to store a value, how to shape a backfill, whether a side finding gets its own bug) stays out of the comment too: settle it with the user in the session before the comment is shown, and list the outcome as a description change. Ask these in the chat as plain text, not in a question dialog. Each one gets the ticket as a link, a few sentences on what the ticket is about, what you found and why a choice is needed, then lettered options (a, b, c) with what each one changes, your recommendation first. The user answers with the letters, without opening the ticket or your draft. The comment asks only people outside the session; a question for another team's developers is one of those and goes in. When a decision changes behaviour elsewhere, say where in the same line.
- **Unchecked** — a third section, after Decide, when a claim couldn't be verified: one line per claim with who can check it.
- The order is always the same: verdict, summary, planned description changes, Decide, Unchecked. Leave out a section that has nothing in it. A ticket that is ready gets one line: the verdict and what was checked.
- Write in the ticket's own language, section names included, and in the tracker's own markup.

Draft the full new summary and description at the same time and show them to the user in the session, next to the comment. The draft is what the planned changes add up to; it stays out of the tracker until step 2.

Show the user the comment and post it **only after they say so**. Look first for an analysis comment from an earlier run: update that one rather than adding a second.

A separate defect the check turned up beside the ticket's subject doesn't wait for step 2: no open decision changes it, and while it lives only in a comment nobody owns it. Show the user its text next to the comment, create it on the same go, link it to the ticket, and name its key in the comment.

## Step 2: the rewrite

Run it when the user comes back to the ticket. Read the replies since the comment and sort the decisions into answered and open. An answer the user gives in the session counts; put it into the ticket with the rewrite, so it isn't only in the chat.

- **Decisions still open** — show the user the comment cut down to what remains, update it on their go, and stop. A half-rewritten ticket reads as settled.
- **All answered, and the user approves the planned changes** — rewrite.

The rewrite:

- **The ticket's own language.** Don't translate a ticket. One written in two languages keeps one of them: the one the project's or the user's instructions set, English otherwise.
- **Corrections applied** in place, with the recounted numbers and their window.
- **Answers folded in** where they belong. A "questions for development" section turns into the answers or disappears; the decisions made go into the required behaviour, not into a log of who said what.
- **The tracker's own structure** for the ticket's type: current state, required change, steps to reproduce. One fact lives in one field.
- **The author's content otherwise unchanged.** Don't restyle what was correct, and keep the links and attachments.
- **The summary** names the real subject once the analysis has moved it.

Show the user the final text as a preview, together with the text of any follow-up ticket the answers called for (the other half of a split, a task a decision created), and write only on their go. Create and link the follow-up first, so the rewrite and the comment can name its key. Then write the ticket, post one line on it saying what changed, and read it back to confirm the fields took.

Don't move the ticket's status or assign it unless the user asks.
