---
name: pull-request-review
description: >-
  Review an existing pull request of the current repository, given its number
  or GitHub URL. Use when the user asks to review a PR, passes a PR link or
  number for review, wants review comments or replies posted on a PR, or
  hands over review feedback received on a PR to evaluate and address.
---

# Pull Request Review

Review the given pull request thoroughly and report findings. Reviewing does not authorize posting, approving, merging, or editing code.

## Workflow

1. Resolve the PR from the number or URL with `gh pr view <pr> --json number,title,body,url,author,isDraft,baseRefName,headRefName,headRefOid`. The PR must belong to the current repository; if the URL points elsewhere, say so and stop.
2. Read the repository instructions and the PR description. Note the intent the PR claims, its known limitations, and the language the description is written in.
3. Read the diff with `gh pr diff <pr>` and enough surrounding code to judge callers, ownership, and conventions. Check out the PR (`gh pr checkout <pr>`) only when the current branch is the repository's default branch (`main`/`master`) and `git status --porcelain` is empty; switch back to that branch when the review is done. Otherwise leave the working tree alone: fetch the head (`git fetch origin pull/<pr>/head`) and read files with `git show <headRefOid>:<path>`.
4. Read existing reviews, comments, and CI state (`gh pr view <pr> --json reviews,comments`, `gh pr checks <pr>`). Do not repeat points that were already raised or resolved.
5. Note `git status --porcelain`, then launch fresh, read-only reviewer subagents in parallel: one applying [pr-code-quality-review](../pr-code-quality-review/SKILL.md) always, and one applying [mkr-code-quality-review](../mkr-code-quality-review/SKILL.md) for non-trivial code changes or when strict review is requested (skip it for trivial docs/config/typo diffs). Pass the PR intent (not conclusions), base/head (`baseRefName`, `headRefName`, `headRefOid`), diff or fetched ref, relevant source paths (including unchanged helpers, base classes, or configs the PR relies on), project rules, the PR description with its known limitations, CI state, and existing reviews/comments (so reviewers do not repeat already-raised points). If independent review is unavailable or fails, report the blocker and ask how to proceed; do not silently substitute self-review.
6. Check that `git status --porcelain` is unchanged, then synthesize the review reports in the parent: deduplicate overlapping points, verify any doubtful claim against source, and let correctness/security win over simplification. Report to the user in the conversation's language with a verdict (approve, comment, or request changes) and a small set of findings ordered by severity, each with file/line, the concrete failure mode or cost, a suggested fix, its net risk against the base branch, and how it was verified. `Blocking` is only for regressions or new risks introduced by the PR. Answer each known limitation from the description ("agree" or "not sufficient, because ..."). State what was not verified; do not invent test evidence.

## Received Feedback

When asked to address review feedback, treat each point as a claim, not a task:

1. Verify it against the code and reproduce it where possible. Call out points that are wrong, inflated, or style preference, and say why.
2. Classify each valid point as introduced by the PR or pre-existing (unchanged code broken by new inputs or invariants from the PR counts as introduced by the PR).
3. For each valid point introduced by the PR, say why earlier work or review missed it.
4. Fix only valid points within the PR's scope. Name pre-existing issues instead of silently fixing them.
5. Re-verify each fix against the reproduction.

## Posting

Post only when the user asks for it. Prefer one review with inline comments over scattered single comments. Prefix each comment with its severity (`[blocking]`, `[important]`, `[minor]`) and keep its verification line, so a wrong claim is visible at once. Submit it as a plain comment review; approve or request changes only when the user explicitly says so. Verify the target PR before any write.

## Comment Language

Everything posted on the PR (review body, inline comments, replies) uses the language of the PR's description, no matter how many comments follow. Do not switch to the language of the conversation, of other commenters, or of earlier comments. Code, identifiers, and quoted output stay unchanged.
