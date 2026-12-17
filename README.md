# harness-kit

Architecture notes for running multiple AI coding agents in parallel without shipping slop. The interesting part is not orchestration — it is verification.

## Problem

Coding agents report success in prose, and that self-report is not evidence. When several agents work in parallel, the failure mode is not "no work happened"; it is plausible-looking work that was never verified, or a fix that is larger than the defect. This repo collects the operating rules that kept that from happening: separate task selection from execution, gate every claim on an artifact, and record what actually merged.

## What's inside

- [Outer loop / inner loop](docs/loops.md) — task selection as a separate failure domain from execution.
- [Verification gates](docs/gates.md) — the four gates, why each exists, and the slop each one catches.
- [Proof-of-work ledger](docs/ledger.md) — measurement schema for tracking outcomes over time.
- [Merge economics](docs/economics.md) — what tends to predict whether an external PR merges.
- [Case studies](docs/case-studies.md) — failure patterns and the gates that would have caught them.
- Reference snippets:
  - [The red-green gate](snippets/red-green-gate.md)
  - [OSS merge economics](snippets/oss-merge-economics.md)
  - [Next.js static export basepath fetch bug](snippets/nextjs-static-export-basepath-fetch.md)

## How to use it

Read the documents and copy the invariants into the glue code around whichever agents you already run. This is not a framework you install: there is no runtime, no package, and no build step.

## Status

- Living architecture notes and case studies, not a library or benchmark.
- The case studies describe failure patterns observed while running external OSS work; treat them as design notes rather than controlled experiments.
- No runtime code and no CI workflow. There is currently no `LICENSE` file in this repository, so default copyright applies.

## Links

- Repository: <https://github.com/yqecea/harness-kit>
- Related project: [oysana/lam-stack](https://github.com/oysana/lam-stack) — script-enforced version of these gates.
- Related project: [sessionlens](https://github.com/yqecea/sessionlens) — trace and token-cost debugging for agent sessions.
