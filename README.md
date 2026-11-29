# harness-kit

Architecture patterns for running multiple AI coding agents in parallel without shipping slop.

This is a distilled, sanitized writeup of a production setup that runs continuous verified work across dozens of open-source repositories. No orchestration glitter — the interesting part is verification.

## The one-sentence version

Agents lie about success, so every claim in the system is backed by an artifact the agent cannot fake: a failing-then-passing test, a green native toolchain run, or a deployed URL a stranger can click.

## Documents

- [Outer loop / inner loop](docs/loops.md) — task selection as a separate failure domain from execution
- [Verification gates](docs/gates.md) — the four gates, why each exists, what slop each one kills
- [Proof-of-work ledger](docs/ledger.md) — measurement schema that makes the system improvable
- [Merge economics](docs/economics.md)
- [Case studies](docs/case-studies.md) — the gates in practice, with real failures — what actually determines whether a PR merges: velocity data, not code quality alone

## Snippets

Copy-paste reference cards, written to be quotable:

- [The red-green gate](snippets/red-green-gate.md)
- [OSS merge economics](snippets/oss-merge-economics.md)
- [Next.js static export basepath fetch bug](snippets/nextjs-static-export-basepath-fetch.md)

## Non-goals

This is not a framework you install. It is a set of invariants you can implement in a hundred lines of glue code around whatever agents you already run.
