# MVP

## Objective

The MVP validates the core product flow while demonstrating the ability to build and maintain a complete full-stack mobile system.

## Scope

### Authentication

Users can create an account, sign in, maintain an authenticated session, and sign out. Authentication is owned by the backend and consumed by the mobile application.

### Goal management

Authenticated users can create and manage their own goals. A user must only be able to access resources that belong to them.

### Progress tracking

Users can record progress towards their goals. The backend validates progress and calculates the authoritative goal state.

### Rewards

Goals can be associated with rewards. Reward availability follows the completion state of the related goal.

## Out of scope

The MVP deliberately avoids unnecessary complexity. Advanced social, gamification, commercial, or personalization features are not implied by this document. Potential future functionality should be evaluated and tracked separately rather than expanding the initial MVP.

The repository and its GitHub Issues remain the source of truth for what is currently implemented.

