---
name: babysit-pr
description: "Watch a GitHub PR or GitLab MR, address new feedback and CI failures, and stop when its external AI review and merge checks pass."
---

# Babysit a Pull Request

Watch one pull request (GitHub) or merge request (GitLab) — the one for the current branch, or the one given by number/URL — and keep it moving by running the address-pr flow round after round, until it is done — the required reviewer's approval covering the current head, every discussion resolved, pipeline green, mergeable with the base — or it's merged/closed. Prefer native PR events when `WatchPullRequest` or `subscribe_pr_activity` is available; otherwise wait on the background waiter, a script that watches the PR without a model; poll every few minutes, backing off as it stays quiet, only in a runtime that can't run that script in the background.

For GitHub review-thread writes during each address-pr pass, use `~/.claude/bin/gh-review-thread reply THREAD_ID BODY_FILE` or `~/.claude/bin/gh-review-thread resolve THREAD_ID` when installed. Its owner allowlist at `~/.config/gh-review-thread/owners` must permit the write; do not bypass a refusal. Only if the helper is absent, use the raw `gh api graphql` mutations `addPullRequestReviewThreadReply` and `resolveReviewThread` as described in address-pr. GitLab keeps the `glab api` discussion notes and `resolved=true` calls.

## The loop

**Delivery mode.** If the user invokes [release](../release/SKILL.md), reuse this watch and its waiting transport. Store `deliveryMode: merge-and-deploy` and the scoped authorization in the existing state file; read the mode at the start of every round and again before stopping on readiness. When enabled, the four ready conditions hand off to release's merge/deploy phases instead of ending the watch. Resume an in-progress delivery phase through release without running another address-pr pass. An ordinary babysit invocation remains a readiness-only watch; it does not authorize merge or deploy. A merged target in delivery mode also resumes through release so a restart or an external merge does not discard the pending deployment; a closed, unmerged target still stops.

Resolve the target PR and its canonical URL once, then keep watching that same one. Discover `WatchPullRequest`, or `subscribe_pr_activity` in Claude Code web and Remote Control sessions, by name and description, including namespaced variants exposed in restored chats, before selecting the waiting transport below, and check whether Auto-fix is on for this PR (the desktop app's PR status reports it). Keep the target, transport and delivery mode in the watch's state file so later events and restored chats reuse them. Each round:

1. **Check the stop conditions first** (see below). For a readiness-only watch, if the PR is done, or merged/closed, stop and give the final report — don't keep working a finished PR. In delivery mode, hand a ready or merged target to release instead; a closed, unmerged target still stops. An approval alone does not finish it: if a condition is still unmet, this round works that condition.
2. **Otherwise run one address-pr pass** by invoking the address-pr skill: it resolves conflicts with the base, addresses the open/unresolved review comments, handles failing CI, and pushes once — but only if something actually changed. Just invoke it every round and let it no-op when nothing has changed; don't try to pre-detect new activity yourself. A round with nothing new is a no-op, and that's expected; most rounds while you wait on a reviewer will be quiet.

   **Merge the base only when you have to.** In a babysit round the pass merges `origin/<base>` only in three cases: the PR conflicts with the base, the host refuses to merge a branch that is behind (see *Detecting the stop signal*), or the round pushes other changes anyway. A base that merely moved ahead is not a reason to merge or push. A sync-only push reruns the whole pipeline on an unchanged branch and cancels the run in progress, and the base branch's own pipeline tests the merged result after the merge anyway. Unstacking a PR whose PR underneath has merged is not a sync; it still happens as address-pr describes.
3. **Wait** — with the native watch, yield until a PR event; with the background waiter, arm it and yield; with the polling fallback, schedule the next round using *Waiting between rounds* below. Each native PR event re-enters this skill at step 1: fetch current host state, check the stop conditions, otherwise run one address-pr pass. The event's “ready” label does not replace the four conditions or authorize merging. Run the first round immediately after arming the watch, without waiting for an event or timer.

## When to stop

For a readiness-only watch, stop the loop and report when the PR is **done**. In delivery mode, these conditions trigger release's final recheck and delivery instead. Readiness takes all four together, not any one of them:

1. **Approved by the external AI reviewer, or by the owner for an RFC PR**. See *What counts as an approval* below.
2. **Every discussion resolved**, except a non-blocking finding (an opening comment whose leading P2/P3 severity tag contains "non-blocking", posted by a reviewer whose verdicts count, regardless of the opening review's state; the GitHub waiter also accepts threads opened by an APPROVED review for compatibility) that the author has answered with a fix or a reason: it no longer holds the PR. The author resolves non-blocking threads after replying and pushing any fix; if permission prevents resolution, the answer still suffices, and the reviewer resolves its own answered non-blocking threads on its next run, covered head included. P0/P1 threads and RFC question threads remain the reviewer's to resolve.
3. **The pipeline green** on the current head, or no CI to wait for under the rule in release's step 1: the repository has no CI at all, or no workflow ran for the head 10 minutes after the push and its changed files match none of the workflows' path filters.
4. **Mergeable with the base** — no conflicts, and not held back for being behind where the host requires an up-to-date branch. Otherwise, being behind doesn't count against this; see step 2 of the loop.

An approval on its own is not done. A PR can carry a current approval and still be unmergeable: a red pipeline, one unresolved thread, or a base that blocks the merge each leave it stuck, and none of them resolve themselves. Keep working the remaining conditions — that is what the address-pr pass is for — and stop only once all four hold at the same time, on the same head. Anything that moves the head resets the ones that depend on it.

Stop immediately, without waiting for the four, when any of these is true instead:

- **Merged or closed.** In delivery mode, a merged target resumes through release; a closed, unmerged target stops.
- **Gone quiet in the polling fallback** — about 4 hours have passed with no update to the PR: a run of quiet rounds (roughly a dozen, as the wait backs off) where nothing changed — no new commits, comments, reviews, or CI results, and nothing for you to do. Stop, say so, and let the user re-run to keep watching. Any real update resets this clock, so an actively moving PR is never abandoned. The clock also never predates this watch, so it can't already be spent when you arrive: a PR nobody has touched in days still gets its first round and then its full four hours (see *Waiting between rounds*). This stop is for a PR that goes quiet **while you watch it**, never a reason to decline to start. Native watches wait without polling turns and use the host's delivery cap instead.
- **Hard error** — the PR or branch is gone, auth fails, or a push is rejected in a way a retry won't fix. Stop and report rather than spinning on it.

### What counts as an approval

Condition 1 is met when the required reviewer has signed off on the current head, or on an earlier head that covers it by base-sync or the answered-findings rule (see below). It's an *approval* when that reviewer's latest review is a formal approval (GitHub: its newest `reviews` entry is `APPROVED`; GitLab: an active MR approval) **or** a review/comment genuinely signals go (LGTM, "approved", "ship it", 👍) — judge intent, not keywords: "not approving until you fix X" is not approval, and neither is a comment that merely describes or acknowledges the change, the loop's own address-pr replies included.

For a PR titled with `[RFC]`, the required reviewer is the human owner who owns the repo or requested the RFC. When using `~/.claude/bin/wait-pr-ready`, pass the owner's login as `--human-reviewer LOGIN`. Verify that the sign-off came from that login and carries no `<!-- posted-by-agent -->` marker. The waiter ignores every post from that login carrying the marker. For other PRs, the required reviewer is the external AI reviewer.

**The watch never supplies that approval itself.** Reviewing the PR yourself and then stopping on your own verdict is the watch approving its own work. If nothing reviews this PR, condition 1 simply never comes true and the watch ends at the quiet cap — report that plainly instead of signing off in the reviewer's place.

For a PR that requires AI review, keep working after a teammate approves and report that approval separately.

An approval speaks for the head it named; for a later head when the approval left at least one non-blocking finding, every finding it left is answered or resolved, and the changes since approval total at most 30 lines anywhere in the PR; and for every later head that differs from it only by a base-sync: a merge of the base in, or a rebase onto it, that left the PR's authored lines as they were. Count each changed span as the larger of its old-side length and its added lines, summed across files in the diff from the approved head to the current one: 30 carries, 31 needs a fresh verdict, and unknown or empty hunks do not carry. An approval with no findings carries only by base-sync. The reviewer skips re-review and posts nothing on a covered head, because review-pr counts its approval as still standing there, so waiting for a fresh one only runs the watch into its quiet cap. When the head has moved since the approval, run the base-sync test in review-pr's *Re-reviewing a PR you have already reviewed* between the head the approval named (the full sha in the verdict, or the commit a GitHub review was submitted on) and the current one. Read the approved head's lines against the base the PR had when the approval was posted: a stacked PR retargeted after its base PR merged has a new base, and against it the old head also carries the merged base PR, so it never matches (when that base branch was deleted on merge, its PR's last head stands in for it). Identical authored lines keep condition 1 met, even when the sync resolved conflicts: a resolution that reverts either side changes those lines. A difference that meets neither the base-sync nor answered-findings rule means the approval no longer describes what is on the PR, so condition 1 is unmet until the reviewer approves the new head.

Transient trouble — rate limits, a flaky network, a single failed API call — is *not* a stop: treat that round as a no-op and try again next round.

## Waiting between rounds

### Native PR events

When `WatchPullRequest` exists, call it with `{"url":"<canonical PR/MR URL>"}` once when starting the watch, before the immediate first round. Record `transport: native` only after success. The tool attaches the PR if necessary and enables its watch; attachment alone does not enable watching. On subsequent PR events, reuse the persisted watch rather than arming it again. Schedule no `ScheduleWakeup`, `CronCreate` or backup heartbeat for this transport. A tool refusal or failure is not tool absence: report the reason and stop rather than bypassing ownership or watch limits with polling.

Before the final report, or before handing a ready/merged target to release's delivery phases, call `WatchPullRequest` with the same URL and `stop: true`. Stop only this PR watch; leave unrelated wakeups and PR watches intact. If release returns to readiness waiting, arm a new native wait. When converting a restored polling round to native events, cancel its recorded backup heartbeat and do not schedule another polling wakeup; cancel a still-pending polling wakeup only through a mechanism that targets that owned job. Do not use session-wide stop to remove unrelated jobs.

In Claude Code web and Remote Control sessions the native watch is `subscribe_pr_activity` (`{owner, repo, pullNumber}`), and `unsubscribe_pr_activity` stops it: use them where this section says `WatchPullRequest` and `stop: true`. Its "repository is not configured for this session" refusal is fixed with `add_repo`, then a second call; it is not a reason to fall back to polling.

For `WatchPullRequest`, the host app must be running and the machine awake. Its native watches persist through restart and pause after 20 event deliveries; do not automatically re-arm a paused watch to reset that limit. Its pause and refresh-failure notices ask the user to resume or repair access. Do not add a timer to enforce the polling fallback's quiet cap.

### Background waiter

Use this transport when neither `WatchPullRequest` nor `subscribe_pr_activity` is available and the runtime can run a background command that resumes the session when it exits (Claude Code's `run_in_background` or Antigravity's background `run_command`), for a GitHub PR or a GitLab MR, with Auto-fix on or off. It reads the PR without a model and wakes the session only for something a round acts on: readiness, findings, a conflict, a CI failure, or a new head. Keep `transport: waiter` in the state file.

The waiter is `~/.claude/bin/wait-pr-ready <canonical PR URL> --head <head sha>`, installed by this repo's `bin/setup`. Run it as one background shell command (`run_in_background`). It polls with backoff (1m, 1m, then every 2m) and exits with a one-line reason:

| Exit | Reason | Next |
|---|---|---|
| 0 | All four conditions hold on the head (including base-sync/answered-findings coverage); ends with activity mark | Recheck fresh host state and stop (or hand to release); if host disagrees, re-arm with `--refused <mark>` |
| 10 / 11 | Merged / closed | Run the merged-or-closed stop |
| 12 | Head moved | Arm a waiter for the new head unless one already watches it |
| 13 | ~4 hours with no activity on the PR | Run the quiet stop |
| 14 | Open thread awaits author (newer than `--after`) or new findings landed (`--until-review` also exits on covering approval) | Run an address-pr round; re-arm left-open threads with `--after <mark>` or pass `--reviewer`/`--human-reviewer` if needed |
| 15 | Head conflicts with base | Run an address-pr round to resolve; if unresolved, record `knownConflictHead` and re-arm with `--known-conflict` |
| 16 | Check/pipeline failed on the head (newer than `--after`) | Run an address-pr round to fix or retry; if unchanged, re-arm with `--after <mark>` |
| 17 | `--merge` refused (PR changed, `[RFC]` without `--merge-rfc`, or host block); never retried | Never run bare `gh pr merge`/`glab mr merge`; inspect reason and return to round or wait with `--refused <mark>` |
| 18 | `--merge` sent but merge confirmation timed out (merge queue / async merge) | Read PR on host (`MERGED` → stop; still open → wait); never merge again |
| 2 / other | Usage error, 6 consecutive read failures, or script error | Hard-error stop |

End every round by ensuring one waiter is running for the current head (stop any previous waiter task first; never schedule `ScheduleWakeup`, `CronCreate`, or a backup heartbeat alongside it). Always take `--after` from a printed waiter mark or your own PR-read timestamp (never a future typed time). Read [references/waiter-details.md](references/waiter-details.md) for `--merge` / `--merge-rfc` delivery behavior, `--no-ci` / `--reviewer` / Actions-run rollup rules, Auto-fix coexistence, and GitLab MR checks.

### Never claim a wait you haven't armed

Tell the user you are waiting for CI, a review or an approval only while a native watch, a background waiter or a polling wake-up is armed for this PR. If none is, say the watch has ended and what is still unmet, so they know to re-run it.

### Polling fallback

Use only when native PR watches and background waiters are unavailable (a runtime that kills background processes on turn end or cannot resume from them, such as the Codex app). Read [references/polling-fallback.md](references/polling-fallback.md) for the backoff cadence table, state-file rules, activity-mark floor, and backup heartbeat.

## Detecting the stop signal

Conditions 2-4 come straight off the host: unresolved threads from the PR's discussions, the pipeline status for the current head (not for an older one — a stale green says nothing), and whether the base blocks the merge. Read all four each round rather than assuming an earlier round's answer still holds.

For the base, GitHub reports `mergeable` and `mergeStateStatus` (`gh pr view <pr> --json mergeable,mergeStateStatus`). `CONFLICTING` is a conflict. `BEHIND` means branch protection requires the branch to be up to date. Right after the head or the base moves, `mergeable` reads `UNKNOWN` for a while. Then fetch and run `git merge-tree --write-tree origin/<base> HEAD`: it exits 1 on a conflict and touches neither the worktree nor the index. On GitLab, the MR's `detailed_merge_status` (`glab api projects/:id/merge_requests/<iid>`) reads `conflict` for a conflict, and `need_rebase` when the project's merge method requires an up-to-date branch.

### Reading it off the PR

- **GitHub:** `gh pr view <pr> --json state,mergedAt,reviews,comments` — stop on a `state` of `MERGED`/`CLOSED`, or count condition 1 met on a reviewer whose *latest* `reviews` entry is `APPROVED`, or on an approval-style go-signal (a "LGTM"/`APPROVED` left as a plain comment or review, not just the Approve button) landing either as a top-level `comments` entry or in a `reviews` body. GitHub keeps stale `APPROVED` reviews in the list after later changes, so go by each reviewer's newest review, not any historical one.
- **GitLab:** `glab mr view <mr>` shows the MR's state, its approvals (who has approved), and its notes — stop on a merge/close, or count condition 1 met on an approval-style note. An AI reviewer's verdict usually arrives as a note, with or without a formal approval, so read the notes and not just the approvals list.

When checking an RFC's approval, use the owner's login and marker check above. For AI verdicts, look for the reviewer's identity line. The posting account does not settle it: a reviewer posts under a dedicated bot account when one is configured for the repo and under the PR author's own account when none is.

## Report

Stay silent on quiet rounds. Most rounds while you wait on a reviewer find nothing new — address-pr makes no change and there's nothing to say, so say nothing, and don't surface address-pr's own per-round report on those rounds either. Speak up only on a round that actually did something — a brief note of what it changed or pushed. When the loop ends, give one summary: why it stopped (all four conditions met — say who approved and on which head, and name the current head too when the approval carried by base-sync or answered findings — or merged, closed, cap reached, or the error), and where any condition still stands unmet if you stopped for one of the other reasons, everything addressed across all the rounds (conflicts resolved, comment fixes, CI handled), and anything still uncertain or unresolved — the same honesty address-pr reports with on a single pass. If the PR picked up a person's approval, say so there too, so the user knows it's sitting on the PR and can decide what it's worth.
