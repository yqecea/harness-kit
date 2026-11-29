# Verification gates

Four gates, ordered by cost of what they catch. No gate trusts the agent's own report.

## Gate 1: red-green proof

The regression test must FAIL on the base commit and PASS after the fix. Not "tests pass" — the transition is the evidence. A test that passes before and after proves nothing about the fix. This one rule kills most agent slop because slop cannot fake a state transition.

## Gate 2: native toolchain only

The repository's own lint, typecheck, and test commands exit zero. The moment an agent writes a custom harness to "verify" its work, it will verify whatever is convenient. If the native toolchain is too heavy to run, the target fails the outer loop — do not shim around it.

## Gate 3: fresh-context adversarial review

A separate agent instance, given only the diff with no history of intent, tries to break the change. Context is contamination: the original agent knows what it meant to do and reads that into the code. The reviewer sees only what is there.

## Gate 4: live-path verification

For anything a user will touch, click the primary path in production after deploy. Builds lie too: everything compiles, tests pass, and the demo button parses a 404 page because a fetch() missed a basePath prefix. The user path is the only truth.

## What each gate kills

| Gate | Slop it eliminates |
|---|---|
| red-green | fixes for the wrong bug, no-op changes, "fixed" by accident |
| native toolchain | convenient verification, environment excuses |
| fresh-context | self-deception, overfit to intent |
| live-path | deploy-time breakage invisible to CI |
