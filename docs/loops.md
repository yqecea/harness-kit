# Outer loop / inner loop

The single most important structural decision: task selection and task execution are separate loops with opposite failure modes.

## The outer loop is pessimistic

Its job is to reject. Nine out of ten candidate tasks should die here. Rejection criteria are mechanical, not judgmental:

- Does the target repository merge external PRs at all? Measure: count of merged PRs from non-member authors in the last 14 days. Below a threshold, walk away — no matter how good the fix would be.
- How fast? Median time-to-merge tells you whether your work will be reviewed this decade.
- Does CI run on fork PRs without manual approval? If a human must click a button before tests even run, your iteration loop is broken.
- Is the defect crisp? Reproducible on the default branch, with a failing behavior you can name in one sentence. Vague issues produce vague fixes produce rejections.

## The inner loop is optimistic but verifiable

Given a task that survived the outer loop, execution assumes success is possible — but every claim must carry proof:

1. Reproduce the defect on the base commit. No reproduction, no fix — you are guessing.
2. Write the regression test first. Watch it fail. That failure is the only evidence you are fixing the right thing.
3. Fix. Watch the test pass. Run the repo's own lint, typecheck, and test suite — its native commands, not your harness.
4. Have a fresh context review only the diff, adversarially.

## Why the split matters

A single loop conflates "should we do this" with "can we do this". Optimism leaks into selection and you work on things that will never merge. Pessimism leaks into execution and you never attempt anything ambitious. Separate loops, separate contexts, separate ledgers.
