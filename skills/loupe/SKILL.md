---
name: loupe
description: >-
  Assess production readiness through rigorous code review, iterative fixes, and re-review. Use when auditing a branch or codebase for release readiness and resolving findings until only user-blocked work remains.
---

# Loupe

## Goal

Assess production readiness using the thermo-nuclear code-quality review. Keep looping until no actionable issues remain. Defer anything blocked on the user.

## Workflow

1. **Review** the relevant code with the `thermo-nuclear-code-quality-review` skill. Identify production risks and structural quality issues.
2. **Fix** actionable findings with `ponytail` and `lean-code`. Keep each change focused and preserve unrelated user work.
3. **Re-review** the changes with `thermo-nuclear-code-quality-review`. Check that fixes resolve the findings and introduce no new issues.
4. **Commit and open sensible PRs** for the reviewed fixes, following the repository's workflow and authorization requirements. Split unrelated fixes into separate PRs when that improves review.
5. **Repeat** steps 1 through 4 while actionable findings remain. Update an existing PR or open another sensible PR for each completed iteration.
6. **Defer blockers** that need user input, credentials, product decisions, or external access. Record the specific decision or access needed, and continue with independent work.

Finish with a concise production-readiness report: what was reviewed, fixed, committed or proposed for PR, and what remains blocked. Never claim readiness while actionable findings remain.
