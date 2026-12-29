# Specialized review checks

Select checks by the outcome under review. Apply them to both endpoints,
including unchanged code that consumes changed data.

## Formatting changes and rewrites

Use a trusted language parser without loading project plugins. Match symbols by
path and qualified identity, including nested functions, initializers and
registration order. Record parser failures and fall back to raw source when
necessary.

Compare decoded literals and regex flags **at each use site**. A global set of
strings misses moves, removals, multiplicity and changes to reused constants.
Trace conditions, negation, early exits, exception handling, return values and
side effects.

## Checks by surface

| Surface | What to compare |
| --- | --- |
| Policy, templates and prompts | Compare raw bytes with effective output. Check variable bindings, roles, order, weights, truncation, hidden prefixes, selective suppression, refusal handling and postprocessing. |
| Settings and UI | Compare fresh and persisted values, precedence, explicit false versus missing, displayed versus saved state, stale responses, rollout gates and per-user exceptions. |
| Data and permissions | Identify new readers, destinations, logs, retention, deletion, file modes, required credentials and persistent changes to shared services. |
| Packaging and automation | Trace dependency sources, install actions, build arguments, exclusions, entry points, feature flags, telemetry and release-only differences. |
| Specs and verification | Check removed guarantees, weaker assertions, skipped cases, regenerated expectations, lowered gates and misleading success signals. Verify a claimed relocation at its destination. |

For example, a new default may omit a slot in an unchanged template. Cite the
default and binding that cause the omission. If a removed rule referred to a
slot the old implementation already ignored, check whether the change merely
updated obsolete documentation before reporting a regression.

## Authorized sandbox comparison

Use existing trustworthy captures when available. If execution is necessary,
require explicit authorization and a separate disposable sandbox for each
revision. Use synthetic data, bounded resources, no credentials, no host mounts
and no external network. If any prerequisite is missing, report the static
evidence and the unresolved question.

1. Use an independent harness. Hold fixtures and environment constant except
   for required runtime differences.
2. Include a normal control and a pair differing in just the suspected trigger.
   Exercise fresh defaults, explicit settings and a relevant failure case.
3. Capture the final result with an independent local receiver or filesystem
   snapshot. For generative systems, compare outbound payloads before stochastic
   output. Feed identical synthetic responses into both downstream handlers.
4. Keep raw evidence private. Normalize only documented nondeterminism, identify
   remaining confounders and report tests only when results were observed.
