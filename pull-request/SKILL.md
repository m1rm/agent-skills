---
name: pull-request
description: >-
  Create a pull request or merge request, or draft its description, for the
  current branch's changes. Use when the user asks to open a PR/MR or to write
  a PR summary or change description for review on GitHub or GitLab.
---

# Workflow

1. Distinguish a description-only request from permission to create a PR. A request to summarize or draft does not authorize pushing or creating anything.
2. Read repository instructions, inspect `git status`, and establish the intended remote, head branch, and actual base branch; do not assume `main`. Inspect the commits and diff using `git log --oneline <base>...HEAD` and `git diff <base>...HEAD`. Uncommitted changes are not part of a published PR; do not commit them automatically.
3. Before creating a PR, draft the description (format below), note `git status --porcelain`, and launch fresh, read-only reviewer subagents in parallel: one applying [pr-code-quality-review](../pr-code-quality-review/SKILL.md) always, and one applying [mkr-code-quality-review](../mkr-code-quality-review/SKILL.md) for non-trivial code changes or when strict review is requested (skip it for trivial docs/config/typo diffs). Pass the task, base/head, diff text or a readable diff artifact, relevant source paths (including unchanged helpers, base classes, or configs the diff relies on), project rules, validation evidence, and the draft description so the reviewer checks every claim against the diff and validation evidence. State intent, not conclusions: do not describe implementation choices as correct or tell the reviewer which known issues to skip; list known limitations for re-evaluation without justifying them away. Reviewers may read installed dependencies (`vendor/`, `node_modules/`) and query the local database schema read-only, so they can back claims with evidence. They report findings and do not edit or run tests.
4. If independent review is unavailable or fails, report the blocker and ask how to proceed. Do not silently replace it with self-review.
5. Check that `git status --porcelain` is unchanged, then synthesize: deduplicate, verify doubtful claims, and let correctness/security win over simplification. Present substantive findings. Fix in-scope `Blocking` and `Important` findings and skip `Minor` unless trivial and zero-risk; ask before scope-expanding changes. After fixes, run at most one follow-up `pr-code-quality-review` pass scoped to the fix diff and the addressed findings; after that, only `Blocking` regressions trigger another fix. Any other substantive commit added after the last review round gets its own pass before it is pushed.
6. Finalize the description below, updating it for any fixes and review limits. Only claim what the diff and validation evidence support; leave out or explicitly mark anything a reviewer reported as not verified. For description-only requests, draft and return it without running independent review or pushing.
7. Only when PR creation is authorized, verify the destination and push the intended committed branch if necessary (never force-push). Use the available GitHub CLI workflow for GitHub; use the host's supported workflow for other providers. Do not assume GitHub for a GitLab merge request.
8. Create the PR with the verified base/head, title, and description, then return its URL. Never merge or deploy as part of this skill.

---

# Pull Request Format

When creating a pull request or describing code changes for review, always
structure the description using the following three sections.

## 1. Summary

Provide a concise overview of the most important changes introduced by this
pull request. Focus on the "what" — the key modifications, additions, or
removals — so a reviewer can grasp the scope at a glance.

- Keep it to a few bullets or a short paragraph.
- Highlight only the changes that affect behavior, public APIs, or
  architecture.
- Omit trivial formatting or refactoring unless it is the primary purpose of
  the PR.

## 2. Problem

Describe the original problem or motivation that necessitated these changes.
Explain why the current state was insufficient, incorrect, or sub-optimal.

- State the issue clearly (bug, missing feature, performance bottleneck,
  technical debt, etc.).
- Include context such as error messages, user reports, or observed
  behavior.
- If a ticket or issue exists, reference it here (e.g., "Closes #123").

## 3. Solution

Propose the approach taken to tackle the problem outlined above. Explain the
"how" and "why" of the fix or implementation.

- Describe the chosen strategy and any trade-offs considered.
- If alternative approaches were considered, say why this one was chosen.
- If applicable, note any follow-up work, known limitations, or areas that
  need extra scrutiny during review.

---

## Usage Notes

- Use present tense (e.g., "Fixes race condition" rather than "Fixed race
  condition").
- Keep the total description scannable.
- If the PR is a work in progress, mark it as draft and add a **WIP**
  notice at the top.
