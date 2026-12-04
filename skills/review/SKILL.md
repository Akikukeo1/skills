---
name: review
description: Coordinate code reviews using available review Skills proportionately to the scope, complexity, and risk of changes.
---

## Skill usage

Use the following Skills when available and appropriate to the review scope:

- $deep-review: primary review methodology.
- $review-defects: behavioral, logical, and state-management defects.
- $review-conventions: repository-specific rules and conventions.
- $security-audit: only when changes affect security-sensitive behavior,
  trust boundaries, authentication, authorization, or untrusted input handling,
  or when initial inspection reveals a concrete security concern.
- $yomiyasu: when reviewing Japanese wording or documentation.

Apply Skills proportionately to the size, complexity, and risk of the changes.
Do not invoke every Skill mechanically.

Start with targeted inspection and escalate to deeper analysis only when
justified by the observed changes or potential impact.

Delegate bounded, distinct concerns to subagents when useful.
Independently verify their findings before including them in the final report.

Do not expand into a repository-wide security audit unless explicitly requested.
Do not invent substitutes for unavailable Skills or claim to have used them.
