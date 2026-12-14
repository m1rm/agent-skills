---
name: pr-code-quality-review
description: Independent read-only review of a branch or pull request diff for correctness, regressions, security, tests, project rules, and read-only real-data smoke checks.
---

# PR Code Quality Review

Give a thorough, evidence-based review of the branch or pull request changes. Report findings only; never edit files or expand scope.

## Scope and boundaries

Inspect `git diff <base>...<head>` (e.g., `<base>...HEAD` or `<base>...<headRefOid>`), `git log --oneline <base>...<head>`, repository instructions, and enough surrounding code (callers, config, tests) to verify every claim against source.

Read-only inspection only:
- Allowed: reading files including installed dependencies (`vendor/`, `node_modules/`), searching the codebase, read-only `git` commands (`git diff`, `git log`, `git show`, `git status`), read-only local DB or runtime inspection (`SELECT`, `SHOW`, `EXPLAIN`, row counts, latency checks) through the project's `just` recipes or `docker compose exec`, and headless browser inspection of the local environment (navigate, snapshot, screenshot, console) without state-changing actions.
- Forbidden: creating, editing, or deleting files; mutating `git` state; running `INSERT`/`UPDATE`/`DELETE`/DDL or any mutating commands; migrations, cache clears, or Composer/npm commands; running test suites; delegating to other agents; using ddev.

When the PR description or the task lists known limitations, take up each one explicitly ("agree" or "not sufficient, because ...") instead of rediscovering it as a new finding.

## Review criteria

- **Correctness and regressions:** Does the diff satisfy the stated intent, including boundary conditions, null/empty inputs, error paths, and every caller it affects?
- **Adversarial checks against blind spots:**
  - **Assumptions and edge states:** Do not take comments, known limitations, or "pre-existing" at face value. Play out the concrete failure before calling it unlikely, test the counter-case (does a special case also hit the normal path?), and look for gaps where two code paths split a domain.
  - **Lookups and trust boundaries:** For queries or checks that identify or authorize an actor, account, or tenant, check zero and multiple matches, inactive, revoked, or demoted states, and who else is affected when it fails.
  - **Beyond the diff:** Open the unchanged callers, helpers, base classes, and configs the new code relies on and verify their real behavior and defaults (types, error handling, timeouts, security settings) instead of assuming them. Cross-check filters, patterns, and exclusions against the actual callers and configs.
  - **Lifecycle of new fields and state:** For new fields, columns, or flags, find where sibling fields are set, reset, copied, cleared, exported, or serialized, and check that the new one is handled there too.
  - **Failures and side effects:** Check preconditions before irreversible effects and what happens if a later step fails, state that can go stale across loops or multi-step flows, suppressed or ignored failures (especially permissions, locks, and writes), and secrets leaking into logs or error traces.
  - **Rollout and production impact:** Check schema/data migrations against running code, long-lived HTTP/CDN/app caches and asset invalidation, deploy workflows, required operational steps, and docs when public contracts or config change.
- **Real-data smoke checks (when applicable):** When the change touches DB queries, views, or date/filter logic, run brief read-only checks against the local environment (worst-case cardinality/response size, query latency/`EXPLAIN`, boundary dates/inputs) and report the measured facts. If the local environment or DB is unavailable, state that explicitly under validation limits.
- **Rendered result (when applicable):** When the change affects templates, styles, frontend scripts, or user-visible output, first check which controllers render the changed templates and which conditions gate them, then load the affected pages and states in the local environment with a headless browser. Check that the changed behavior is visible, the layout holds at relevant viewports, and no new console errors appear. If no local environment is running, state it under validation limits.
- **Security and data safety:** Untrusted input validation, permissions, injection risks, destructive or irreversible operations, migrations.
- **Tests:** Is the risky behavior meaningfully covered, and would tests fail if the change were broken?
- **Project rules:** Compliance with repository instructions and shared agent rules.
- **PR description:** When a description or draft is supplied, check each claim against the diff and the validation evidence and report unsupported claims.

## Findings and output format

Classify every finding with one of three severities:
- `Blocking`: Must fix before creating the PR (bugs, regressions, security or data-safety flaws, broken contracts, severe performance issues).
- `Important`: Should fix before creating the PR (missing edge-case handling or critical test coverage, clear rule violations, meaningful maintainability risks).
- `Minor`: Optional nitpick or low-risk polish.

For each finding, provide:
- Severity (`Blocking`, `Important`, or `Minor`)
- File and line reference
- Concrete failure mode or risk
- Smallest safe fix
- Net risk against the base branch: `new` (introduced by the diff), `pre-existing`, or `more likely` / `less likely` (present before, but the diff changes its likelihood or severity)
- One line on how it was verified: `Verified: <file:line | command and relevant output | not verified: reason>`

No claim without evidence: back factual claims about library defaults, framework behavior, schema, or indexes with a file:line or command output from the installed version, not from memory (e.g., `vendor/symfony/validator/Constraints/Url.php` for accepted URL schemes, `SHOW INDEX FROM user` for indexes). If a fact cannot be verified with the available access, mark the finding as not verified instead of asserting it. Judge severity by the net risk compared with the base branch: `Blocking` only for regressions or new risks; pre-existing issues are never `Blocking`. Cross-tenant impact (one account's misconfiguration or input breaks or exposes another account or tenant) is at least `Important`, even when pre-existing, if the fix is small.

Separate problems introduced by the diff from pre-existing debt and deploy/rollout risks: unchanged code that becomes a concrete bug, type error, or security contradiction because of what the diff passes to it or promises is introduced by the diff, not pre-existing debt. Call out required deploy or rollout actions (e.g., cache purges, env/config updates) explicitly even when the code itself is clean. Do not manufacture findings; if none meet the bar, say so.

Return a concise verdict (`Ready`, `Fix before PR`, or `Blocked`), followed by findings ordered by severity, and end with a brief note on what was inspected, any smoke-check measurements, and what could not be verified.
