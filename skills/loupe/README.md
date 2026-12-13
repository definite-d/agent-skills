# Loupe

Assess production readiness with rigorous code review, focused fixes, and repeated verification.

## When to Use

- Auditing a branch or codebase for production readiness.
- Fixing and re-reviewing quality findings until no actionable issues remain.
- Defer issues that need user input, credentials, product decisions, or external access.

## Workflow

1. Check the branch, worktree, and staged/unstaged changes. Inspect relevant open PRs and their diffs, including combinations of PRs. Do not duplicate issues they already address; mark PR overlap blocked if it cannot be verified.
2. Review remaining issues with `thermo-nuclear-code-quality-review`.
3. Fix actionable findings with `ponytail` and `lean-code`, then re-review.
4. Commit reviewed fixes and open or update sensible PRs, following repository workflow and authorization requirements.
5. Repeat the state-check, review, fix, re-review, and commit/PR cycle until no actionable issues remain. Defer user-blocked issues and report what is needed.

## Structure

- `SKILL.md` - Full production-readiness workflow
