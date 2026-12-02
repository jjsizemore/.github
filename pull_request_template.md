## Executive decision

<!--
READ THIS FIRST — decision in under a minute. Keep ONLY decision-relevant facts here;
all detail goes below. Update this section on every push that changes the verdict,
check state, or risk — a stale top section makes the PR not decision-ready.
Link every PR / issue / run you mention with its full GitHub URL.
-->

- **Recommendation:** <!-- Merge | Merge after <X> | Hold | Close — one line why -->
- **Decision needed:** <!-- None — auto-merge on green per standing approval | Approve merge | Approve prod effect | Choose <A vs B> -->
- **What this does:** <!-- 1-2 lines, plain language, user-visible effect -->
- **Main tradeoff:** <!-- what we give up / accept with this approach -->
- **Main concern:** <!-- worst credible risk + blast radius; "none identified" is a valid entry -->
- **Checks:** <!-- Green | Red: <name each failing check plainly — never hide a red> | Still running -->
- **State:** <!-- Not merged | Merged, not deployed | Deployed + proven: <link> — merged is not landed -->
- **If not merged:** <!-- what stays broken / blocked -->
- **Rollback:** <!-- one line; full path under "How to undo" below -->

---

## Summary

<!--
Explain what changed, why it matters, and what outcome reviewers should expect.
For bug fixes or reliability work, name the root cause, the user/operator impact, and how future debugging is facilitated.
-->

Risk tier: low

<!-- One of: low | medium | high | release-sensitive. -->

<!-- GitHub records PR author, branch and commit provenance. Keep local worktree paths out of PR descriptions. -->

## Changes

-

## Related Issues

No related issue found.

<!-- Use Closes/Fixes/Resolves #123 only when this PR fully completes the issue. Link issues with full GitHub URLs. -->

## Testing

- Command run: <!-- exact command(s) you ran -->
- Observed outcome: <!-- what you observed: pass/fail counts, status -->

## How to undo

<!-- Concrete revert/disable path, e.g. "Revert this PR", plus any verification needed after undoing. -->

## Risks & Notes

- No database migrations.
- No dependency changes.
- No new environment variables.

## Agent Closeout Checklist

- [ ] Branch is current with the PR base branch.
- [ ] Only intentional files are staged and committed.
- [ ] PR body is accurate for the actual diff.
- [ ] Required local validation is listed above.
- [ ] Hosted checks are green, pending with a blocker named, or this PR remains draft.
