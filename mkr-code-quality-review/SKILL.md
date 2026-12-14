---
name: mkr-code-quality-review
description: Review a diff for structural maintainability problems and substantial simplification opportunities when a strict code-quality review is requested, including during pull-request preparation.
---

# MKR Code Quality Review

Give a demanding, evidence-based review of the requested changes. Look for ways to remove complexity while preserving behavior. Report findings; edit only when separately authorized.

## Scope and integration

Establish the actual base/head or use the supplied diff. Read enough surrounding code to judge ownership, existing extension points, and project conventions.

Read the PR description (or the drafted one) before reviewing. Take up each stated known limitation explicitly ("agree" or "not sufficient, because ...") instead of rediscovering it as a new finding.

The `pull-request` and `pull-request-review` workflows run this skill in its own reviewer next to `pr-code-quality-review`; it supplies simplicity and structure criteria without replacing correctness or security review. In a read-only reviewer task, report findings without edits or test execution.

## Evidence

No claim without evidence. Back every statement about library defaults, framework behavior, or the database schema with a file:line reference or command output, and check it before reporting:

- Library behavior: read the installed code in `vendor/` (or `node_modules/`), e.g. `vendor/symfony/validator/Constraints/Url.php` for which URL schemes are accepted by default. Do not rely on memory of upstream docs or other versions.
- Database indexes and columns: check the actual schema, e.g. `SHOW INDEX FROM user` via the project's `just`/`docker compose` setup, or the migrations and entity mappings. Read-only queries and file reads are allowed in a read-only review; edits and test runs are not.

If a fact cannot be verified with the available access, say so and mark the finding as unverified instead of asserting it.

## Review criteria

- Seek substantial simplifications that delete concepts, branches, state, or layers. Prefer an existing option, hook, or helper over a new mechanism.
- Flag scattered special cases, repeated conditionals, and feature logic leaking into shared infrastructure. Explain the ownership or state-model problem behind them.
- Question wrappers, generic frameworks, and pass-through helpers that add indirection without reducing complexity. Extraction is useful only when it improves cohesion or reuse.
- Flag casts, unclear optionality, suppressed errors, and silent fallbacks (including ignored return values on security or durability calls) that conceal broken contracts. Preserve necessary validation at external boundaries.
- Treat file growth as a signal to inspect cohesion. Crossing 1,000 lines alone is not a blocker; identify the concrete responsibility or navigation problem.
- Flag partial updates that can leave inconsistent state. Suggest parallel execution only when operations are independent and it meaningfully improves the flow.

## Findings and judgment

Prioritize structural regressions and high-value simplifications over cosmetic cleanup. Be direct, but support each finding with a file/line reference, the concrete maintenance cost or failure mode, and a simpler alternative with its tradeoff.

Compare net risk against the base branch. Classify each finding as one of:

- **new**: introduced by the diff (including unchanged helpers whose contract breaks under new inputs or invariants introduced by the diff),
- **pre-existing**: already present on the base branch,
- **more likely / less likely**: present before, but the diff changes how likely or severe it is.

Rate each finding `Blocking`, `Important`, or `Minor`. `Blocking` is only for real regressions or new risks. Pre-existing debt and optional improvements are never blocking. A plausible refactor or personal style preference is not enough to block approval. Recommend broader restructuring only when its benefit justifies the scope.

Return a small set of actionable findings ordered by severity. Each finding ends with one line stating how it was verified (`Verified: <file:line | command and relevant output | not verified: reason>`), so a wrong claim is visible at once. If no findings meet the bar, say so. State relevant validation limits without inventing test evidence.
