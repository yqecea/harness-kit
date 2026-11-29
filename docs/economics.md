# Merge economics

The uncomfortable truth of high-throughput OSS work: whether a PR merges has surprisingly little to do with how clever the fix is.

## What actually predicts merges

Measured across dozens of repositories and hundreds of external PRs:

1. **Repository velocity** — nothing else is close. Some repositories merge external PRs in under 2 hours median. Others never merge external PRs at all, regardless of quality. Identify the first kind, ignore the second.
2. **Diff size** — small diffs merge roughly 3x faster. 15-60 lines is the sweet spot. Past 200 lines review cost kills you.
3. **Defect crispness** — maintainers merge what they can verify at a glance. "This off-by-one truncates the last row" merges. "This refactoring improves consistency" does not.
4. **CI friction** — repositories where CI runs automatically on fork PRs merge fast. Repositories requiring manual CI approval, CLA signatures you lack, or GPG signing stall indefinitely.
5. **Freshness** — a fix for a bug filed 6 hours ago beats a fix for a bug filed 6 months ago, because the maintainer's context is warm.

## What does not predict merges

- How long you spent on it
- How architecturally elegant it is
- How much the maintainer "should" want it

## Saturation dynamics

High-velocity repositories attract other contributors doing the same analysis. Fresh crisp defects in fast repositories are claimed within hours — including weekends. The practical consequence: your window is measured in hours from issue filing, and scanning speed is a competitive advantage. Batch-scan multiple repositories on a schedule, verify occupation status before investing a minute of execution.

## The honest conclusion

Volume without merge rate is spam. The discipline is walking away: from slow repositories, from vague defects, from occupied targets. The ledger tells you whether your walking-away instincts are calibrated.
