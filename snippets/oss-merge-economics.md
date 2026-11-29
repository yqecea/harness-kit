# OSS merge economics: measured rules for getting external PRs merged

Measured across dozens of repositories and a continuous stream of external PRs.

1. Repository velocity beats everything. Count merged PRs from non-member authors in the last 14 days. Below 5, do not engage regardless of how good your fix is.
2. Median merge time tells you where to hunt. A repo merging in 2h median is worth ten merging in 2 weeks.
3. Diff size: 15-60 lines is the sweet spot. Small diffs merge roughly 3x faster. Past 200 lines review cost kills the PR.
4. Crisp defects only: reproducible on default branch, nameable in one sentence. Vague issues produce vague fixes produce rejections.
5. CI friction is binary. Fork PRs must run CI automatically. CLA gates you have not signed, GPG requirements, manual approval: walk away or fix access first.
6. Freshness window: crisp bugs in fast repos are claimed within hours, weekends included. Scanning speed is competitive advantage.
7. Volume without merge rate is spam. Rolling merge rate below 50% means tightening the filter, not increasing throughput.

Part of https://github.com/yqecea/harness-kit
