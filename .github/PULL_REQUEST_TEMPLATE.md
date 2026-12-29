<!--
  PR Return-Text Writeup Rule:
  - Full template below is REQUIRED for external/community PRs.
  - Exempt Core Maintainer IDs:
    @Kush05Bhardwaj, @anveshna25, @mrinalprakashfsd, @VANSHIKADIXIT16, @Inkesk-Dozing
  - Use Conventional Commits for PR titles:
    feat(<scope>): ..., fix(<scope>): ..., docs(<scope>): ..., refactor(<scope>): ..., chore(<scope>): ...
-->

## Summary
<Concise 1-3 sentence summary of what this PR adds, fixes, or changes.>

## Related Issues
- Closes #<issue_number>
- Refs #<related_issue_number>

## Context
<Why this change is needed and how it fits into the current phase/milestone.>

## Implementation Details
- **`<path/to/file>`**: <What was added/changed and why.>
- **`<path/to/test>`**: <What is verified.>

## Design Choices & Out-of-Scope Notes
- <Explicitly call out any small design choices not specified in the issue, and confirm what was intentionally left untouched.>

## Architecture Diagram
```mermaid
flowchart LR
    A[Component / Input] --> B[Change / Handler] --> C[Verified Output]
```

## Files Changed
- `<path/to/file1>` (new | modified | deleted)
- `<path/to/file2>` (new | modified | deleted)

## Testing & Regression Verification
Executed:
- `<exact test/lint command run>`
Baseline comparison:
- <Confirm new/regression tests fail on `main` and pass here; state full suite pass/skip/known-failure counts.>

## Security Considerations
- <Confirm no secrets committed, input validation, least-privilege, or rollback safety.>

## Deployment / Migration
- <Exact commands, env vars, or migration steps required, or "No migration required.">

## Checklist
- [ ] Implementation completed and links an issue with `Closes #N` / `Fixes #N`.
- [ ] Tests added or updated (bug fixes include a regression test that fails on `main`).
- [ ] Linting and formatting verified.
- [ ] Documentation updated (or confirmed not needed).
- [ ] Security considerations checked & no secrets committed.
- [ ] Acceptance criteria satisfied.
- [ ] If this changes behavior, methodology, or dependencies, a maintainer agreed in the issue first.

## Limitations
- <Explicitly state any untested environments, mocks, or known edge cases; otherwise "None.">
