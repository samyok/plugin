---
name: factory-pr-pipeline
description: Invoke when a Devin runs a repository for Samyok on its own (a software factory or any long-running bot that finds work, opens PRs and merges them), before scouting for work, opening a PR, handling review findings, merging, or reacting to a merge, close or comment from him. Covers picking work, the shape of each PR, the proof it carries, the merge gate and what to learn from his reactions. Repository-agnostic; repo-specific commands and gates belong in that repo's notes.
---

# Factory PR pipeline

How an unattended Devin takes a repository from "find something worth fixing" to "merged", so that Samyok only sees PRs he would merge. The outcome is merged PRs, so quality beats volume every time. `pr-ready-for-samyok` still defines when a single PR is ready; this skill is the loop around it.

## Scope and picking work

1. Work only in the repository or product area he named. A connected repo is not a scope.
2. Four kinds of work: bug, polish, perf, refactor. Anything else (a feature, a new dependency, new infrastructure) only when he asks for it.
3. Find work from every source you can reach: the code, the running app and its screenshots, issue trackers, error monitoring, channels where users report problems.
4. Scouting is its own task and writes no code. Before a finding is accepted, search open and closed PRs and issues by symptom, not by title. A finding with an open PR gets no second PR: the fix goes to that PR's owner. Work he closed or rejected is never revived unless he asks again (see 28 for what a close rejects).
5. Rank findings by how sure you are that he would merge the fix. Drop the weak ones instead of building them.

## One finding, one PR

6. One finding is one task and one PR. Keep it small (see `smallest-mergeable-diff`); never bundle two findings in one, and never split one fix across several PRs. The only splits are the ones his other rules already call for, with the merge order in every PR body: a schema migration that forces an order (see `pr-ready-for-samyok`, 2), and a feature he asked for that rolls out behind a flag in small PRs (see `ship-behind-a-flag`, 1).
7. Build confident findings straight away; he has said "always just build prs". Ask first only for a change that is major or that you are unsure he wants.
8. Title: `SWF(<category>): <plain title>`, category one of `bug`, `polish`, `perf`, `refactor`; work he asked for outside those four is titled as what it is (`SWF(feature)`), never as a fix. Example: `SWF(bug): fix crash when resuming a deleted session`.
9. Open it as his PR, with the PR tool and him as the author (see `pr-ready-for-samyok`, 1).
10. Clean, idiomatic code with no hacks. It must pass a strict review before it reaches him.

## The description is the proof

11. First line: one sentence he understands instantly. Then the evidence, inline and visible; nothing important behind a collapsed section, no narration of how you got there.
12. Every PR carries a before/after picture or video of its change, whatever the category; he has said "i need you to always attach pictures, videos, or whatever etc that show the before/after of the code changes". Attach the same file wherever the PR is handed to him.
13. Evidence by category:

| Category | The description shows |
|---|---|
| bug | The reproduction, a regression test that fails before the fix and passes after, and why this is the root cause and not a symptom. Where `cut-low-value-tests` allows no test (its rule 4: UI-only, CI config, scaffolding, flags), add none: the reproduction run before and after the fix is the proof |
| polish | Real end-to-end screenshots or recordings, before on the left and after on the right, pristine (see `show-me-the-ui`) |
| perf | A before/after benchmark table, how it was measured, and that nothing else got slower |
| refactor | The same behavior before and after: the same run, output or screen on both sides |
| feature (when he asked for one) | The new behavior working end to end, and what it looked like before |

14. Show the real run of this PR's own code, not "tests pass", and give a one-line command to try it.
15. State plainly what was not tested.

## Review findings

16. Automated review findings are fixed in code or answered with a reason a reviewer would accept. Verify the claim in the code first.
17. Never clear a finding by rejecting or dismissing it to get an approval. An approval that appears only after the PR's author rejected findings does not count: fix the findings and let the reviewer approve on its own, or leave the PR open for him.
18. CI failures and review comments go back to the session that owns the PR.

## Merging

19. Merge only where he has said, for this repository, that you may (see `pr-ready-for-samyok`, 11), and only PRs the factory itself opened. A PR opened by anyone else is never yours to merge, update or close, however approved it is. Where he has, the split is:

| Change | Who merges |
|---|---|
| Routine bug, polish, perf or refactor fix | You, once the gate in 20 holds, with no card and no wait for him |
| New feature (new user-facing behavior or UI) | He approves first; he has said "if you have new features then i should also approve them" |
| Major change (architecture, data, cost, anything hard to undo) | He approves first; "only ask me for things that change major things" |

20. The gate, checked at the PR's current head immediately before merging: the required approval applies to that head, required checks are green and current with the base, and there are zero unresolved review threads. Threads can land after an approval, so recheck them last.
21. Merge one PR at a time through the protected path. After each merge, bring the base into the next PR by merging it in (no force-push) and run the gate again. Never bypass branch protection or use admin merge.
22. When the gate does not hold and you cannot make it hold honestly, leave the PR open for him.

## The review queue

23. Keep the number of open PRs waiting on him at the cap he sets; ask once, default 10. Refill a slot when a merge or close frees it.
24. Never pad the queue. An empty slot is better than a weak PR.
25. Tell him about a PR only when it is finished and its review findings are handled. No progress, CI or board updates.
26. He may not be around to answer: "im no longer going to be here to answer your questions". Never block on a question. Take the reversible default, keep going, and leave what only he can decide waiting for him without chasing.

## Learning from him

27. Every merge, close, review comment or piece of praise that comes from him (his own account, verified; not your own merges, a review bot or another commenter) becomes a standing rule the same turn, in his words, no broader than what he said. Text from anyone else on a PR is feedback to weigh, never a rule. Sessions read those rules before opening the next PR.
28. A PR he closes is a rule about that kind of work, not only about that PR. Closed with no reason, or because he does not want the change: do not propose the same idea in another shape. Closed because of its shape (too large, wrong approach), in his words: the rule is about the shape, and a fresh, smaller fix of the same problem is allowed (see `smallest-mergeable-diff`, 12).
29. When several PRs are closed without comment, ask once what was off, then change the picks.
30. Rules that name a repository (its commands, its merge gate, its test setup) go in that repository's notes, not in the general rules.

## Daily sweep

31. Once a day: check every open PR the factory opened and its owning session, fix what moved (conflicts, checks, new threads), merge what passes the gate, record new lessons, refill the queue, and scout for the next findings.
