---
name: rfc-review
description: "Review an RFC PR or MR from the problem up: measure the problem, test the chosen path against it, settle any change to the plan with the user before posting it, then keep reviewing until it is settled."
---

# Review an RFC

An ordinary review checks a change against its own description. An RFC review first asks whether the description is solving the right problem at the right size. Use this for a PR or MR whose title carries `[RFC]`, when the user names it for review. It adds to [review-pr](../review-pr/SKILL.md)'s *RFC pull requests* rules, which still govern what is posted: one thread per finding and per question, no approval while a question is open.

## Whose RFC it is

Settle this before step 1, because it decides who "the owner" is. The owner is the person who decides the RFC. That is the user only when they wrote it, had an agent write it for them, or say it is theirs. Being asked to review an RFC doesn't make the user its owner, and neither does deciding what this review argues for. When someone else opened the PR and nothing says the RFC is the user's, treat it as someone else's. Ask only when the signs conflict.

The rest of this skill is written for the user's own RFC. When it is someone else's, the user is a reviewer, and these rules replace what it says about the owner:

- **Never call the user the owner**, on the PR or in the session. Never post their answer as a decision, the owner's or anyone's, or quote it as one: the author would build it into the spec.
- **Plan changes (step 5) still go to the user first.** They decide what your review argues for, not what the RFC does. Post what they back as a proposal from the review, with its evidence, on the line it changes. The author may refuse it with a reason. While a change waits on the user, its finding names the gap and says a proposal may follow, not that the fix is with the owner.
- **Open questions are settled with the author on their threads.** Give the user your position on each in the report. When no evidence settles a question, say on its thread that it is for the author and the RFC's owner, and don't ask the user to decide it.
- **Decisions the spec records belong to the author and the RFC's owner**, including one that turns down your proposal. Accept it and resolve the thread, unless your evidence shows a defect: then argue the defect as a finding. Tell the user about it, but don't ask them to confirm or overrule it. Skip report item 6.
- **The watch (step 7) pauses only while a proposal waits on the user.** A question waiting on the author or the RFC's owner is what the waiter is for.
- **Merging (step 8) is not yours to offer**, and an approval is a reviewer's verdict, not permission to merge.

If you posted something as the owner's decision and it wasn't, correct it on the PR at once. Name each point it touched, so the author can reopen what they adopted because of it.

## Who changes the plan

Assume nothing is decided, even where the RFC records an owner decision: a decision made before the evidence can be reopened by it. Reopening one is the owner's choice, made in the session (step 5), not an argument to hold with the author.

**The plan changes only through the owner.** A finding names what is wrong or missing, with the evidence, and the author answers it. A fix that completes what the RFC already sets out to do belongs in the finding. A change to the plan is different: another path, a part added or dropped, a different order, a rollout gate or its pass criterion, a duty for the owner, a recorded decision reversed. Put each of those to the owner in the session before it reaches the PR (step 5). An author, above all an agent, tends to adopt a reviewer's suggestion as written and may record it as decided, so a suggestion posted on the PR changes the plan without the owner. When you can't tell which kind a fix is, treat it as a change to the plan.

## 1. Read the problem before the solution

Read the specs, then the issues and incidents they cite, then the docs for how the area works today. Write down, for yourself, the problem in one paragraph and the harm it is supposed to cause. If you can't, that is the first finding.

## 2. Measure the problem

An RFC argues from incidents; a review checks them against production. Where the repository's rules allow read-only access, measure:

- **The loss the RFC exists to prevent:** how often it happened, on what, and what it cost, over a stated window. Find the system's own record of that loss before trusting a proxy for it.
- **What each cited symptom costs:** money, time and pages, not counts alone.
- **Whether the stated cause is where the loss is.** Trace a few real cases end to end.
- **The numbers each open question says would settle it.** If a question names its test, run the test.

Read how a record is written before you count it: what sets each label or status, which cases are never written, how long rows are kept and whether a later job rewrites them. A count over a column can be true by construction, and a history table may no longer hold what the system saw at the time. Search the tracker and your own notes for earlier measurements of the same thing first.

Give every number with its window and source, and say what it can't show. The author will copy your figures into the spec, so write each one to stay true when quoted alone. Say what you could not measure.

## 3. Check the RFC's picture of today

Verify its claims about current code against the code, as review-pr asks. Look hardest at the claims the design leans on: who decides what at run time, what is stored and what is derived, which process may act on which resource. A design built on a wrong picture of today fails in the part nobody reviewed.

Steps 2 and 3 are independent once the problem is written down, so run them in parallel where the runtime allows: one pass per part of the RFC for the code, one for production. Verify yourself the findings your review will rest on.

## 4. Test the chosen path

- **Proportion.** Set each part's cost (new state, new roles, new duties in critical processes) beside the measured harm it removes. Name the parts that carry most of the machinery and what they buy.
- **The normal state.** Find the condition the design treats as an exception and check how often it holds. A design that pages, stalls or starves in the common case is wrong at the root, however it handles the rare one.
- **What it removes.** For each rule, table or timer that goes, find what it protected and what protects that now.
- **Failure and rollout.** Follow a failure through the new paths under the conditions that trigger them. Check that backing out works against the migrated state.
- **Neighbours.** Read the other designs in flight in the same area and check the two agree where they meet.

## 5. Settle plan changes with the owner

If a smaller or different design reaches the same goals, or the review calls for any other change to the plan, take it to the owner in the session first. Give them:

- the evidence that the chosen path is larger than the harm, or that the plan needs the change;
- the change in a few numbered steps;
- what it still needs from the original, and what it costs.

Put your recommendation first and ask in one message (a question card where the runtime has one). When the change is another path for the whole design, post nothing until they answer: the answer decides which findings are worth posting. For a smaller change, post the rest of the review and hold only that point. Its finding names the gap and says the fix is with the owner.

- **The owner takes the change.** Post it as a `[new question]` thread on the line that records the approach, with the evidence and the steps, quoting the owner's words with the date.
- **The owner keeps the RFC's path.** That settles it. Post nothing about the alternative, shape every finding to the chosen path and don't raise it again. Evidence that turns up later goes to the owner, not to the PR.

The rule holds in every later round, and for a small change as much as a large one.

A headless run has no session to ask in. It posts the change as a `[new question]` thread marked as the owner's call, as step 6 describes, so the author doesn't adopt it before the owner answers.

If the path is right, say that plainly and keep the findings to its gaps.

## 6. Post and report

Post per review-pr. In a headless review run, such as one a review-scan watch starts, stop there: there is no session to ask in, so the PR is the whole report, a question only the owner can settle stays a thread waiting on the owner, and the watch carries the later rounds. Skip the rest of this step and steps 7 and 8.

In a session the owner is reading, tell them, in this order:

1. the verdict on the path in one sentence;
2. the problem as measured;
3. what could go wrong with the proposal;
4. the plan changes you put to them and what they decided, if any;
5. your position on each open question, with the data behind it;
6. each decision the spec records as the owner's that they haven't made in this session.

Don't contest a decision from item 6 on the PR: the author may have it from the owner elsewhere, and only the owner can say.

Then ask the owner, in the session, every other question only they can settle: an open question you and the author can't settle, and a question the RFC missed that needs their call. Never ask them in a PR comment, but mark each such question as the owner's on its thread, so the author doesn't settle it without them. Say why it is theirs (it reopens a recorded decision, or no evidence settles it), that it is waiting on the owner and has been put to them in the review session, and that it shouldn't be settled on the PR. Address the author there, not the owner. Put all the questions in one message after the report (a question card where the runtime has one). Each one stands on its own, with your recommendation first and the evidence for it. When the owner answers, post the answer on the question's thread, quoting their words with the date, so the author can move it into the spec's decisions.

The review ends at the design. Never suggest implementing it: don't offer to start a delivery step, write its code or delegate it, during the review or after the RFC merges. The owner asks for that when they want it.

## 7. Keep reviewing

Use [review-loop](../review-loop/SKILL.md) until the RFC merges, closes or goes quiet.

**Stop watching while anything waits on the owner.** When a question is waiting on the owner, arm no waiter and stop one that is running. Their answer can replace the design, so the author's pushes in the meantime aren't worth a round, and each round would bring the same question back. The questions you asked in the session are the notice: add one line saying the review is paused until they are answered. A question that comes up in a later round is asked in the session the same way. The pause ends at the owner's next message in the session: post each answer on its thread, re-read those threads, and start the loop again once nothing waits.

Rules for the later rounds:

- **Review your own proposal as hard as the author's.** When the author adopts a change that came from you, the next round is a first review of a new design. Look for the gaps your suggestion left, and name them as yours.
- **Correct your own numbers in the open.** When new evidence shows a figure you gave was wrong or too narrow, post the correction as a finding on the line that now relies on it, before anything else. A decision may already rest on it.
- **Read how the spec restates your evidence.** The author copies your figures and wording into the spec, and the spec is what gets built. Check each restatement against its source: a paraphrase can turn a true figure into a false claim.
- **Tell the owner what a push records as theirs.** When a new head records a decision as the owner's that this session hasn't heard, name it to them in the session, above all when it grew out of your own comment.
- **Read the delta by phrase.** A spec keeps each paragraph on one line, so a line diff between two heads marks whole paragraphs as changed. Use a word diff to see what the push changed, and check each changed phrase against the thread it answers.

## 8. Merge when the owner asks

Only the owner merges an RFC, and no standing merge rule of the repository covers one. When the owner tells this session to merge it, the merge is theirs, carried out here once the review allows it:

1. Keep the loop going until your review approves: no blocking thread, no open question in any spec, and your formal approval on the current head.
2. Merge through babysit-pr's waiter: `~/.claude/bin/wait-pr-ready <url> --head <approved head> --merge --merge-rfc`, with the reviewer and CI options the repository needs. `--merge-rfc` lifts the waiter's refusal to merge a PR titled `[RFC]`. Pass it only on the owner's word in this session, for this RFC. Never run a bare merge command.
3. Deploy nothing: an RFC changes no code.
4. Report the merge with the head it covers. List what entered the plan from your own suggestions and which decisions the spec attributes to the owner that this session didn't hear, so they can reopen either.
