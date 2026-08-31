# Development Workflow and Roadmap

## Issue-driven development

Each meaningful change originates from a GitHub Issue that defines scope and acceptance criteria.

```text
Issue
  |
  v
Feature branch
  |
  v
Requirements refinement
  |
  v
Implementation
  |
  v
Tests and validation
  |
  v
Pull Request
  |
  v
CI and review
  |
  v
Squash merge
  |
  v
main
```

The `main` branch should remain stable.

Before implementation, the agent treats the Issue Description, Scope, and
Acceptance Criteria as the primary requirements, then inspects relevant code,
rules, documentation, contracts, and schemas. It asks targeted questions only
when that context leaves a material product, architecture, data, security,
contract, or user-experience decision unresolved. Conventional implementation
details follow existing project rules and patterns without additional
questions. This refinement workflow is tracked by
[#37](https://github.com/matmrozdev/reward-goals/issues/37).

## Branch convention

Branches use:

```text
<type>/<issue-number>-<description>
```

Examples:

```text
feat/10-user-registration
chore/3-typescript-config
fix/25-goal-progress-calculation
test/14-auth-integration-tests
```

The repository's current agent and Git hooks contain the authoritative workflow rules.

## Roadmap

### Foundation — Implemented

Establish the workspace, development environment, standards, and technical foundation required for feature development.

Authenticated mobile navigation now uses native iOS/Android bottom tabs with a
themed web fallback under
[#44](https://github.com/matmrozdev/reward-goals/issues/44). Only Goals and
Account are top-level tabs; nested Goal workflows remain Stack routes.

### Authentication — Implemented

Registration, access and refresh tokens, protected API access, secure mobile
session restoration, logout, theming, and mobile server-state foundations are
implemented together under
[#34](https://github.com/matmrozdev/reward-goals/issues/34).

### Goals — Implemented

The MVP [Goal Domain Contract](Goal-Domain-Contract) is finalized under
[#39](https://github.com/matmrozdev/reward-goals/issues/39), and authenticated
Goal persistence and REST management are implemented under
[#40](https://github.com/matmrozdev/reward-goals/issues/40). Real-database Goal
integration coverage and the mobile Goal list and detail experience are
implemented under [#41](https://github.com/matmrozdev/reward-goals/issues/41)
and [#42](https://github.com/matmrozdev/reward-goals/issues/42). Mobile Goal
creation, editing, archival, restoration, and abandonment are implemented under
[#43](https://github.com/matmrozdev/reward-goals/issues/43), completing the
Goal management delivery coordinated by
[#46](https://github.com/matmrozdev/reward-goals/issues/46).

### Progress and Rewards — MVP implemented

The authenticated, date-aware Dashboard summary and its mobile integration are
implemented under [#63](https://github.com/matmrozdev/reward-goals/issues/63),
[#64](https://github.com/matmrozdev/reward-goals/issues/64), and
[#65](https://github.com/matmrozdev/reward-goals/issues/65). Users can record or
undo count progress from the Dashboard and see progress toward the nearest
locked Reward. Broader reward claiming, repeatable rewards, and advanced
progress mechanics remain planned.

### Quality and Portfolio — Planned

Improve testing, reliability, CI/CD, observability, documentation, release automation, and overall production readiness.

This roadmap is intentionally high-level. Milestones and [GitHub Issues](https://github.com/matmrozdev/reward-goals/issues) track the detailed work and are the source of truth for current status.
