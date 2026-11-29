# Case studies: the gates in practice

Real examples from production runs. Names and links are public; each is verifiable.

## Case 1: the YAML emitter that failed its own validation

Target: a CLI that exports eval suites as YAML. The hand-rolled emitter decided whether a scalar needed quoting by checking a few ambiguous shapes. It missed trailing-colon strings (`Summarize:`) and hex/octal-looking strings (`0x10`, `0o17`). The exported file then failed the CLI's own validation on reimport.

Why the red-green gate mattered: the naive fix is "quote more things", which breaks consumers expecting plain scalars. The regression test was the project's own existing roundtrip test, extended with the failing cases: it failed on the base commit for exactly the reported shapes and passed after. The fix ended up being two small pattern additions, not a rewrite of the emitter. Without the gate, the temptation to rewrite would have produced a 200-line diff that no maintainer would merge.

Lesson: the gate does not just catch slop. It actively shrinks the fix.

## Case 2: the type error that only existed in one version line

Target: an agent SDK whose client type rejected the transport objects of the library's own 2.x line under strict type checking. The transport type was built on concrete memory-stream classes; the 2.x library had moved to protocol types.

Why the native-toolchain gate mattered: the correct fix had to typecheck against BOTH the 1.x and 2.x lines, because the SDK supports both. Running only the installed version's typecheck would have produced a fix that broke the other line. The verification matrix (typing tests against both dependency lines, full test suite on both) is what made the PR mergeable rather than a guess. Forty lines, and the review conversation can be about design rather than about whether it even works.

Lesson: "it typechecks" is meaningless without saying against what.

## Case 3: the fix that could not ship

Target: a schema-aliasing defect in a large tooling library. Full red-green cycle completed: reproduction from the issue confirmed, regression test written, fix verified, lint clean. Then the platform rejected the PR creation itself: the repository silently blocks cross-repository pull requests, returning the same 404 as a missing repo.

Why the outer loop exists: an hour of execution was spent before discovering the target could never merge. The outer loop now includes a publishability check alongside velocity — not just "does this repo merge external PRs" but "can an external PR even be opened". The fix itself is preserved on a fork, costing nothing, in case the restriction lifts.

Lesson: merge economics include the platform, not just the maintainers.

## Case 4: the demo that parsed a 404 page

Not an OSS fix — a deployed product. A static-export app deployed to a subpath used an absolute-path fetch for its demo data. Locally everything worked. In production the fetch missed the path prefix, returned the host's 404 page, and the parser reported 74 parse failures on the demo path every visitor clicked first.

Why the live-path gate exists: builds pass, tests pass, types check — and the product is broken in the exact place a user's first click lands. No static analysis catches a wrong runtime URL. The only verification is clicking the primary path in production after every deploy.

Lesson: verification of what the user sees outranks verification of what the build says.
