---
name: full-stop
description: Trigger this if the user says 'full stop', even as a closing "Full stop." that reads like emphasis.
---

# Full Stop

Do the same work as `full-send`, but stop with the PR/MR ready for the user to
merge. Never merge it.

Read [full-send](../full-send/SKILL.md) and follow its workflow, proof rules,
review, and babysitting steps. An explicit "full stop" request authorizes that
work without a separate "full send" request. That includes full-send's
testing permission. A "full stop" request is the permission for the test
methods Proof needs, even when a project file says to ask first, for
example before computer use. Use those methods directly. Its merge
permission does not apply. The overrides below take precedence.

## No merging

You may commit, push, rebase, fix conflicts, and use `--force-with-lease` on
this task's branch. Never merge, enable auto-merge (including GitLab merge when
pipeline succeeds), enter a merge queue or merge train, push to the default
branch, bypass branch protection, or delegate those actions.

Disable existing auto-merge (or merge when pipeline succeeds) and remove the
PR/MR from any merge queue or merge train before work begins; check again
before each push. Report these changes. If you cannot prevent automatic
merging, report the blocker before proceeding.

## WIP on pushback

If the PR/MR is open and the user pushes back in any way (disagrees with the
approach, asks for changes, flags an issue, or questions the diff), mark the
PR/MR as WIP immediately before you investigate, edit code, or reply:

1. Convert the PR/MR to a draft (`gh pr ready --undo` on GitHub, `glab mr
   update --draft` on GitLab, or your PR/MR tool's draft action) if it is not
   already a draft, and add a `WIP:` prefix to the title if it does not
   already have one.
2. Confirm auto-merge (or GitLab merge when pipeline succeeds) is off and the
   PR/MR is not in a merge queue or merge train.
3. If the PR/MR is already merged or closed, stop and report that immediately.
4. If you cannot convert the PR/MR to a draft, still add the `WIP:` prefix,
   disable auto-merge, and warn the user that the PR/MR is still mergeable.

Report when you mark the PR/MR as WIP or ready again. Keep the PR/MR in draft
with the `WIP:` prefix while you discuss or iterate. When the pushback is
resolved and the updated commits are pushed, remove the `WIP:` prefix and mark
the PR/MR ready for review (`gh pr ready` on GitHub, `glab mr update --ready`
on GitLab, or your PR/MR tool's ready action) so CI and review bots run on the
new head before you stop at the gate. If you hand back with an open question or
unresolved pushback, leave the PR/MR as a draft with the `WIP:` prefix.

## Stop at the gate

Use full-send's merge gate as the readiness check. Replace its merge and
final report steps with a handoff. Proof and review must cover the final diff;
recheck behavior changes and meaningful conflict fixes before handoff.

Fetch the target branch and check the live PR/MR's head, base, checks, reviews,
and mergeability (`gh` on GitHub, `glab` on GitLab). Confirm it is open and not
set to merge without the user. If someone else merged it, report that instead.

- **Ready to merge:** the merge gate passes, and the PR/MR is not a draft or
  marked `WIP:`. Leave the PR/MR open and unmerged.
- **Waiting for required approval:** only human approval remains, and the PR/MR
  is not a draft or marked `WIP:`. Confirm that this is the actual blocker.
- **Blocked:** explain what prevents readiness, what you tried, and what is
  needed. Keep the PR/MR in draft with `WIP:` if pushback is unresolved. Follow
  full-send's rules for asking the user.

In T3 Code, call `unwatch_pull_request` before the handoff or a question.
Report the PR/MR link, final head, verdict, proof, reviewer outcome, and
remaining risks. State whether the PR/MR is still open and unmerged, and
whether it is in draft/WIP.
