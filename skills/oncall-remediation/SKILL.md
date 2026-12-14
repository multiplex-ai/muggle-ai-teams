---
name: oncall-remediation
description: "The on-call remediation loop a long-lived on-call session runs for each new finding: capture it as an incident, dispatch the oncall-investigator for a verdict, dispatch the oncall-fixer for a regression or missing-marker verdict while fix budget remains, arm each returned pull request's watcher in this session, and record the outcome on the incident. Other verdicts end in a written report. Lane-agnostic: the sweep, capture, incident-update, fix-budget and mark-seen commands come from the operator's private on-call skill. Use when the on-call session has findings to act on."
---

# On-call Remediation

Turns every finding into a pull request, or a written reason why not, without the operator
starting anything. Nothing merges, deploys or emails on its own.

## Lane commands

The operator's private on-call skill owns everything that names their infrastructure, and
provides these commands. Read it for their exact invocation:

| Command | Does |
| :-- | :-- |
| sweep | Prints the lanes' new findings as JSON. |
| capture | Writes a finding's incident bundle, or adds it as evidence to the open incident for its fingerprint. Returns the incident directory and whether it was new. |
| incident-update | Sets an incident's `status`, `verdict` and `prUrls`. |
| fix-budget | Says whether a fix cycle may start: today's cap not spent, none running. |
| mark-seen | Marks a finding seen, with its pull request link when there is one. |

The incident bundle, verdicts and fixer return lines are fixed by the role's contract; the
oncall-investigator and oncall-fixer agents define them.

## Loop

Take findings in the order the sweep ranks them, one at a time.

1. **Capture.** Run capture before any agent. A finding that joins an already-open incident
   ends here: a fingerprint owns at most one open incident, and its recurrence is evidence,
   not a new investigation. The exception is an incident left `open` with a fix verdict and
   no pull request because the budget ran out: go straight to Fix with its recorded verdict.
2. **Investigate.** Set `status: investigating`. Dispatch `oncall-investigator` with the
   incident directory. Record its `Verdict` with incident-update. A `needs-input:` return
   goes into the written report unchanged.
3. **Fix** — only for `regression` or `missing-marker`, and only when fix-budget allows. Set
   `status: fixing`. Dispatch `oncall-fixer` with the incident directory and the
   investigator's full report, and wait for it: one fix cycle runs at a time.
4. **Arm.** Read the fixer's `PRS`, `VERIFIED` and `DECISIONS` lines. For each pull request,
   arm its review watcher in this session (`/muggle-pr-followup <url>`) — a watcher armed
   inside the fixer died with it. Set `status: pr-open` and `prUrls`, then mark-seen with
   the pull request link.
5. **Report.** Every other outcome ends in a written report to the operator: verdict,
   reasoning, correlation and the incident directory.
   - `infrastructure`, `known-noise`, `customer-environment` — `status: dismissed`, then
     mark-seen. A customer-environment failure is reported, never fixed in our code.
   - A fix verdict with no budget left — investigated and reported, `status` stays `open`, and
     the finding is **not** marked seen: it is unfixed work, so the next sweep after the cap
     resets dispatches its fixer.

## Fixer outcomes

- `PRS: none` — report the fixer's reason; `status` stays `open`.
- `unit=FAIL` or `e2e=FAIL` — the pull request is not ready. Report it to the operator with
  the evidence link as a blocker and leave the watcher unarmed, as muggle-do does for a
  cycle with unrepaired failures.
- Missing or malformed return lines — treat as `PRS: none` and report what came back.

Open `DECISIONS` wait for the operator on the pull requests; the watcher carries the answers.
Never repeat them as a chat question.
