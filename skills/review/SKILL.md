---
name: review
description: >
  Review local Git changes for concrete defects and repository convention
  violations. Supports HEAD, individual commits, branches, staged changes,
  working tree changes, and explicit revision ranges. Use when the user
  requests a code review, defect discovery, or change verification.
---

# Review

Perform an independent, evidence-based review of local Git changes.
Prioritize actionable defects over exhaustive reporting.

## Review scope

Determine the review scope from the user's request.

- HEAD: compare HEAD against its first parent.
- Commit: compare the specified commit against its first parent.
- Branch: compare HEAD against the merge base with the specified base branch.
- Staged: inspect staged changes against HEAD.
- Working tree: compare the current working tree against HEAD,
  including staged, unstaged, and relevant untracked changes.
- Revision range: inspect the explicitly requested comparison.

Default to HEAD when no scope is specified.

Resolve the exact revisions before reviewing.
Inspect repository instructions and the relevant Git diff.
Read surrounding code as necessary, but do not silently broaden
the scope of reportable findings.

All selected Skills and delegated subagents must use
the review scope resolved by this Skill.
Do not independently redefine or broaden that scope.

## Review methodology

Use the following Skills when available and appropriate:

- $deep-review: primary review methodology.
- $review-defects: behavioral, logical, and state-management defects.
- $review-conventions: repository-specific rules and conventions.
- $security-audit: when justified by the security relevance and risk
  of the changes.
- $yomiyasu: when reviewing Japanese wording or documentation.

Apply Skills proportionately to the scope, complexity, and risk
of the changes.

Avoid unnecessary repository-wide audits or redundant investigations.

Delegate bounded, distinct concerns to subagents when useful.
Independently verify their findings before including them
in the final report.

## Investigation

Inspect source files, callers, and tests against the
resolved review snapshot, not an unrelated working tree state.

Inspect relevant callers, dependencies, guards, tests,
repository instructions, and nearby conventions.

For each potential defect, trace:

  triggering conditions -> execution path -> observable impact

Actively seek counterexamples and existing safeguards.
Verify findings against the original review target.

Exclude:

- Duplicate findings.
- Speculative defects without sufficient evidence.
- Unrelated pre-existing issues.
- Personal preferences presented as repository conventions.
- Issues already prevented by existing guards or constraints.

Run targeted tests or reproductions when they materially improve
confidence in a finding and can be executed within the workspace
constraints, applicable repository policies, and selected Skills' constraints.
Ensure that verification uses the reviewed snapshot.

## Evidence requirements

Distinguish evidence types:

- Reproduced: demonstrated by an actual execution.
- Static: established through source-code analysis.
- Unverified: not sufficiently established.

For reproduced findings, record the actual steps, inputs,
and observed results.

Never invent test runs, reproduction results, repository rules,
or supporting evidence.

Distinguish confidence, evidence type, and regression status.
Do not present unverified concerns as confirmed defects.

For convention-related findings, identify the actual documented
or inferred repository convention.

## Finding classification

Keep priority and category separate.

Use the following priorities:

- P0: Critical defect.
- P1: Major defect.
- P2: Meaningful defect with limited impact.
- P3: Minor defect with concrete impact.
- NIT: Nonblocking improvement.

For P0-P3 findings, use a descriptive category appropriate to the
finding, such as correctness, concurrency, security, tests, or docs.

NIT categories must be one of:

- style
- consistency
- tests
- docs
- maintainability
- other

Assign priority according to actual impact and triggering conditions,
not merely the type of defect.

Retain evidence-backed convention mismatches even when
they have no demonstrated behavioral impact.
Classify them as NITs when they are nonblocking.

## Workspace constraints

Treat this as a review-only task.

- Preserve existing user changes and Git state.
- Do not modify existing source files or automatically fix findings.
- Do not commit, push, stash, reset, or switch branches.
- Create temporary files only when necessary.
- Remove only temporary files created by this review.
- Do not publish findings or perform external write operations.
- Do not rely on previous review findings during independent discovery.

If verification requires modifying the review target,
use an isolated temporary workspace when available.

These constraints also apply to delegated subagents.

## Report

Return a concise report in the user's language.

Include:

1. Findings ordered by priority.
2. Review scope and resolved revisions.
3. Verification performed and actual results.
4. Relevant limitations and areas not checked.

Each finding should include:

- Sequential ID (F001, F002, ...).
- Priority and category.
- File path and precise line range.
- Triggering conditions and observable impact.
- Supporting evidence.
- Confidence and regression status.
- Suggested correction.

If no actionable findings are identified, state that explicitly.

Do not manufacture findings to fill the report.
Do not imply that the absence of findings proves correctness.

Honor an explicitly requested output format.
