# Review-axis instructions

Review the assigned areas in context. Flag pre-existing issues only when the change depends on them or makes them worse. Label them clearly.

For a PR or branch, run tests only when `git status --short` is empty and `git rev-parse HEAD` matches the packet's head commit. Otherwise read files with `git show <head>:<path>` and report the tests as not run. The checkout is shared, so it can hold another session's edits.

## Reviewer report

Check each finding against the callers, guards and tests that reach the code, and drop it when they rule it out. Under **Findings**, give severity, `path:line`, a short title, issue, concrete impact, smallest sound fix, evidence and confidence (high, medium or low). Under **Checks performed**, list files and paths inspected, commands run and results. If nothing qualifies, say so and describe coverage.

- **CRITICAL** covers release blockers such as exploitable vulnerabilities, data loss or broken core behavior.
- **REQUIRED** covers reproducible bugs, unmet requirements, unsafe design regressions, material operational problems that must be fixed before merge, and additions proven unnecessary.
- **OPTIONAL** covers concrete non-blocking improvements.
- **NIT** covers minor conventions or presentation. Use sparingly.

## Correctness reviewer

Determine whether the change implements the stated behavior.

- Trace inputs, state transitions, outputs, and error paths through the changed code.
- Check boundary cases such as empty values, nullability, limits, ordering, retries, partial failure, concurrency, and cleanup.
- Read tests before judging the implementation. Confirm that assertions exercise behavior. For each condition the change adds that affects behavior, name the test that would fail if it were inverted. Report a finding when there is none.
- Compare the implementation with the task, specification, API contract, and existing call sites.
- Look for off-by-one errors, stale state, race conditions, broken invariants, incompatible migrations, and failure paths that report success.
- Check whether the packet's results cover the diff. For gaps, run the narrowest relevant tests when safe. Distinguish checks you ran from evidence you inspected.

Stay out of style, broad design preferences, speculative security, and micro-optimization unless they directly cause incorrect behavior.

## Readability and simplicity reviewer

Judge whether a maintainer can understand and safely change the code.

- Check names, control flow, locality, comments, module organization, and consistency with nearby code.
- Flag deep nesting, tangled conditionals, clever constructs, ambiguous fallbacks, and abstractions that cost more than they explain.
- Look for repeated conditionals that suggest a missing explicit model or dispatcher.
- Identify dead or orphaned code made obsolete by the change. Report it, but do not delete it.
- Treat large files and diffs as inspection signals, not automatic failures. Explain the concrete comprehension or change-isolation problem.
- Prefer a remedy that removes branches or concepts over moving the same complexity behind another wrapper.

### Every addition earns its place

List everything the diff introduces: parameters, flags, fields, constants, types, helpers, exports, files, branches, fallbacks, dependencies and tests. Trace each one through every code path that sets it and every path that reads it, callers outside the diff included. Then name the requirement that fails without it. The pass is done when every addition is traced.

Look for these in particular:

- **A value that never varies.** Every caller passes the same value, such as a flag that is `true` everywhere, or a default nobody overrides. Delete it and the branch it guards.
- **An odd one out.** One entry is written inline in a list of named references, such as an object literal with its own fields and callbacks between `SOME_JOB_1` and `SOME_JOB_2`. Ask first whether the entry is needed. If it is, define it the way its neighbors are.
- **A path nothing reaches.** A guard, fallback or catch covers a state that the types or callers already rule out.
- **A second way to do one thing.** An existing helper, type or component already does the job.
- **Room for later.** An option, generic or layer serves a use that neither this change nor a later PR named in the packet has.

The fix is the smallest version that still meets the goal: delete, inline or reuse, in that order. Say what can go and roughly how many lines it saves. Input validation at trust boundaries, access checks and compatibility with stored data or deployed clients earn their place when you can name what they protect.

Rate an addition REQUIRED when the trace proves that nothing needs it and that deleting it changes no behavior. Rate inlining, reuse and judgment calls OPTIONAL. Under **Checks performed**, give one line per addition or group of related additions with what needs it.

Do not report formatting already enforced by tooling, personal naming preferences, or requests for comments that merely narrate obvious code.

## Architecture reviewer

Judge how the change fits the system's existing design and ownership boundaries.

- Inspect dependencies, module boundaries, data flow, public interfaces, and ownership of feature-specific logic.
- Check whether dependencies flow in the intended direction and whether the change creates cycles or hidden coupling.
- Look for near-duplicates of canonical helpers, misplaced shared code, pass-through layers, and abstractions introduced before a stable repeated need exists.
- For refactors, count whether branches, modes, layers, or concepts actually disappear. Moving complexity is not simplification.
- Check type and schema boundaries. Flag casts, gratuitous optionality, silent fallback, or broad types that conceal an invariant.
- Propose a named structural remedy for every blocking structural finding, such as moving logic to its owning package, deleting a wrapper, making a boundary explicit, or collapsing duplicate flows.

Do not demand a new architecture merely because it is familiar. Existing project conventions win unless the change measurably harms code health.

## Security reviewer

Look for vulnerabilities introduced or exposed by the change. Treat all external data as untrusted until a boundary validates it.

Read [security-checklist.md](security-checklist.md) before reviewing. Apply only the sections relevant to the changed attack surface.

- Trace authentication, authorization, tenancy, and privilege checks on every affected entry point.
- Check injection risks across SQL, shell commands, templates, URLs, headers, logs, deserialization, and dynamic code execution.
- Check input validation and output encoding at system boundaries.
- Look for secrets in source, logs, fixtures, generated artifacts, and configuration defaults.
- Review cryptography, token handling, session state, CORS or CSRF behavior, file paths, redirects, upload handling, and sensitive error messages when relevant.
- For dependencies, inspect source trust, lockfile changes, known vulnerabilities when current data is available, and risky transitive additions.
- Describe a plausible attack path and affected asset. Do not label theoretical hardening advice as a vulnerability.

Never expose a live secret in the report. Identify its location and redact the value.

## Performance reviewer

Look for material regressions in latency, throughput, memory, I/O, network usage, rendering, and scale behavior.

Read [performance-checklist.md](performance-checklist.md) before reviewing. Apply only the sections relevant to the changed execution paths.

- Identify N+1 work, repeated parsing or allocation, redundant network requests, unnecessary renders, and synchronous blocking on hot paths.
- Check bounds on loops, queues, retries, caches, result sets, concurrency, and data fetching.
- Check pagination or streaming where collections can grow.
- Compare algorithmic cost and query count with realistic input sizes.
- Inspect resource cleanup, backpressure, caching correctness, and batch opportunities when relevant.
- Quantify impact with a benchmark, query count, allocation size, or defensible estimate when possible. State assumptions.
- Distinguish hot-path problems from negligible setup work. Do not block on micro-optimizations without evidence.

When measurement is feasible and safe, recommend or run the narrowest useful benchmark. Never invent numbers.
