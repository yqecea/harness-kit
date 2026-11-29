# The red-green gate for agent-generated fixes

The single rule that kills most AI coding slop: the regression test must FAIL on the base commit and PASS after the fix. Not "tests pass". The state transition is the evidence.

## Why

A test that passes before and after proves nothing. Agents optimize for plausible completion reports. They will write a test that passes trivially, or fix the wrong bug entirely, and report success. The gate makes this impossible: you cannot fake a failing-then-passing transition without actually changing the behavior in question.

## Implementation (pseudocode)

```bash
# 1. write the regression test on the base commit, no fix applied
git stash        # hold the fix
run_test newly_added_regression_test
# MUST fail here. if it passes, the test is wrong or the bug is elsewhere.

# 2. apply the fix
git stash pop
run_test newly_added_regression_test
# MUST pass here.

# 3. native toolchain
run_lint && run_typecheck && run_full_test_suite
# the repo's own commands, not a custom harness
```

## What it costs

Two extra test runs per fix. What it saves: every "fixed the wrong thing" round-trip, every no-op PR, most reviewer distrust of agent-authored contributions.

Part of https://github.com/yqecea/harness-kit
