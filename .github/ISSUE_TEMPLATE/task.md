---
name: Task / Chore / Docs
about: Track an engineering task, refactor, documentation, infrastructure, or security work item
title: "Implement <task/update>"
labels: ["type:task"]
assignees: []
---

## Overview
<Clear, descriptive summary of what needs to be done and why.>

## Context
<Detailed background, parent epic/feature reference, and user/system impact.>

## Source Documentation
<Link to Architecture Spec, ADR, RFC, or "N/A".>

## Scope
<Exact boundaries of this issue—what is in scope and what is explicitly out of scope.>

## Technical Requirements
- <Concrete technical constraint, flag, exit code, API contract, or SLA.>

## Proposed Implementation
<Detailed approach explaining how this unit should be implemented (include options if open to maintainer choice).>

## Architecture / Workflow Diagram & Screenshots
```mermaid
flowchart LR
    IN[Input / Trigger] --> IMPL[Core Implementation] --> TEST[Verification / Output]
```
*(Attach relevant UI screenshots, terminal outputs, or mockups here if applicable; otherwise omit.)*

## Implementation Checklist
- [ ] <Concrete deliverable 1>
- [ ] <Concrete deliverable 2>
- [ ] Verify checks/tests pass

## Acceptance Criteria
- [ ] <Measurable, verifiable outcome for users/operators.>

## Dependencies
- **Parent Issue:** #<number> (or `None`)
- **Blocked By:** #<number> (or `None`)

## Testing and Validation
- <Exact test command(s) or validation steps required before opening a PR.>

## Security and Operational Considerations
- Follow strict secret hygiene (no plaintext secrets, tokens, or credentials).
- <Any auth, validation, or blast-radius notes.>

## Documentation Requirements
- Update inline comments, README, or docs if public interfaces/configs change.

## Definition of Done
- [ ] PR reviewed and merged; parent feature checklist and milestone updated.

## Before Submitting
- [ ] I searched open issues and PRs and didn't find a duplicate.
- [ ] I removed all API keys, tokens, and secrets from everything above.
