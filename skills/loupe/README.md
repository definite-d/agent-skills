# Loupe

Assess production readiness with rigorous code review, focused fixes, and repeated verification.

## When to Use

- Auditing a branch or codebase for production readiness.
- Fixing and re-reviewing quality findings until no actionable issues remain.
- Defer issues that need user input, credentials, product decisions, or external access.

## Workflow

1. Review with `thermo-nuclear-code-quality-review`.
2. Fix actionable findings with `ponytail` and `lean-code`.
3. Re-review the fixes for resolution and regressions.
4. Commit the reviewed fixes and open or update sensible PRs, following repository workflow and authorization requirements.
5. Repeat the review-fix-commit-PR cycle until no actionable findings remain. Defer user-blocked issues and report what is needed.

## Structure

- `SKILL.md` - Full production-readiness workflow
