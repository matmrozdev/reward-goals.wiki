# MVP

## Objective

The MVP validates the core product flow while demonstrating the ability to build and maintain a complete full-stack mobile system.

## Scope

### Authentication

Users can create an account, sign in, maintain an authenticated session, and sign out. Authentication is owned by the backend and consumed by the mobile application.

### Goal management

Authenticated users can create and manage only their own Goals through the
implemented API. The mobile application can list owned Goals and show their
details, progress, schedule, lifecycle status, and optional reward. Mobile
creation, editing, archival, restoration, and abandonment controls are also
implemented. The Dashboard uses authenticated server data for the user's local
day and supports recording or undoing count progress.

The finalized [Goal Domain Contract](Goal-Domain-Contract) defines finite and
ongoing Goals, optional weekday schedules, lifecycle behavior, archival, and
history-preserving editing rules for the implementation.

### Progress tracking

The MVP uses manual, count-based progress. A `Done` action creates one
historical progress entry and can be undone if recorded accidentally. The
backend validates progress and calculates authoritative Goal state. Finite
Goals complete when their positive target is reached; ongoing Goals have no
target and continue until explicitly ended or abandoned. Planned weekdays do
not determine whether progress is valid, and missed plans do not remove earned
progress or mark a Goal as failed.

### Rewards

One optional, one-time reward with a title may be associated with a Goal. Its
required-progress threshold is independent of Goal completion, so an ongoing
Goal may unlock its reward and remain active.

The Goal contract and API implementation are complete under
[#39](https://github.com/matmrozdev/reward-goals/issues/39) and
[#40](https://github.com/matmrozdev/reward-goals/issues/40). Dedicated API
integration coverage and the mobile read experience are complete under
[#41](https://github.com/matmrozdev/reward-goals/issues/41) and
[#42](https://github.com/matmrozdev/reward-goals/issues/42). Mobile Goal
management is complete under
[#43](https://github.com/matmrozdev/reward-goals/issues/43). Dashboard schedule
metadata, the authenticated summary API, and its mobile integration are complete
under [#63](https://github.com/matmrozdev/reward-goals/issues/63),
[#64](https://github.com/matmrozdev/reward-goals/issues/64), and
[#65](https://github.com/matmrozdev/reward-goals/issues/65).

## Out of scope

The MVP deliberately avoids unnecessary complexity. Quantity-, duration-, and
distance-based progress input, advanced recurrence, notification delivery,
repeatable or stackable rewards, reward claiming, full Goal revision history,
and advanced Progress and Rewards mechanics are outside the Goals delivery
slice. The measurement model remains open to these progress types later, and
future Goal revisions or replacement Goals may preserve history when
fundamental definitions change.

Advanced social, gamification, commercial, or personalization features are not
implied by this document. Potential future functionality should be evaluated
and tracked separately rather than expanding the initial MVP.

The repository and its GitHub Issues remain the source of truth for what is currently implemented.
