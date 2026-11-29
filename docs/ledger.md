# Proof-of-work ledger

You cannot improve what you do not measure, and you cannot prove what you do not record. Every action in the system appends to an append-only ledger.

## Schema

Per task, minimum viable record:

```
timestamp | target | action | outcome | evidence-link
```

Evidence links are not optional. An entry without a link is a claim, and claims are worthless. Links point at things the agent does not control: a PR page, a CI run, a deployed URL.

## Metrics that matter

Derived from the ledger, in order of decision-making power:

1. **Rolling merge rate** — merged / (merged + closed-unmerged). The only honest quality signal of the whole pipeline. Below 50% you are producing volume, not value.
2. **Median time-to-merge per repository** — decides where to hunt next. A repository that merges in 2 hours is worth ten that merge in 2 weeks.
3. **Rejection reasons** — outer loop false-negative analysis. Every closed-unmerged PR gets a postmortem entry: was the defect unclear, the fix wrong, or the repository a bad target?
4. **Time-to-first-feedback** — measures community health better than stars.

## The public ledger effect

Publishing the ledger (a GitHub profile README table generated from the API works fine) changes behavior. When every row is one click from verification, inflation becomes impossible and slop becomes embarrassing. The ledger is a commitment device, not just a measurement.
