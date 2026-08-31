# Mobile Application

## Responsibilities

The mobile application is responsible for:

- presenting application state;
- collecting and validating user input for usability;
- navigation;
- communicating with the API;
- handling authenticated sessions;
- providing responsive feedback to user actions.

Client-side validation improves the experience but never replaces backend validation. Business rules that determine ownership, permissions, reward availability, or authoritative goal state remain on the backend.

## Technology

The application uses React Native, Expo, Expo Router, and TypeScript. Expo
Router remains the source of truth for file-based routes. Authenticated iOS and
Android builds render top-level destinations with Callstack's
`react-native-bottom-tabs` and `@bottom-tabs/react-navigation`; web uses Expo
Router's JavaScript bottom-tab navigator as a graceful fallback. React Native
Unistyles owns the adaptive light/dark theme and semantic design tokens under
`src/theme`. Business-independent, accessible presentation primitives live
under `src/ui`.

TanStack React Query owns server-state caching and mutation lifecycles. React
Hook Form and Zod provide form state and client-side usability validation.
Expo SecureStore protects native refresh-token persistence; access tokens and
web authentication sessions remain in memory.

Additional libraries should be introduced only when they solve a concrete problem. The project prefers maintainability, accessible user experiences, clear state ownership, and observable failure modes over unnecessary abstraction.

## Authentication ownership

Generic HTTP transport lives under `src/api`, application-scoped context and
provider composition under `src/providers`, and generic secure persistence
mechanisms under `src/storage`. Authentication requests, screens, and hooks stay
inside `src/features/auth`; session orchestration and token persistence are
grouped under that feature's `session/` and `storage/` owners. Expo Router route
files remain thin and protect the authenticated route group using runtime
session state.

The mobile foundation work is tracked by
[#32](https://github.com/matmrozdev/reward-goals/issues/32) for theming and
reusable components,
[#33](https://github.com/matmrozdev/reward-goals/issues/33) for React Query, and
the coordinated authentication delivery in
[#34](https://github.com/matmrozdev/reward-goals/issues/34).

## Navigation ownership

The authenticated application exposes only current top-level destinations as
tabs: Goals and Account. Goal detail, creation, and editing remain nested Stack
routes outside the tab navigator, so adding a feature route does not implicitly
add a tab. The root session-aware navigator owns authentication protection and
does not mount authenticated tabs until session restoration succeeds.

Native tab configuration is isolated in a platform-specific adapter. It uses
native icons and behavior on iOS and Android, while the web adapter preserves
the same route names, labels, history behavior, theme colors, and accessible
navigation. Tab screens account for safe areas and native content insets. This
navigation foundation is implemented under
[#44](https://github.com/matmrozdev/reward-goals/issues/44).

## Goal ownership

Goal requests, query keys, server-state hooks, screens, and business-specific
presentation live under `src/features/goals`. The authenticated mobile
experience lists a user's Goals and presents finite or ongoing progress,
optional schedules, lifecycle state, and optional rewards in detail views.
Expo Router continues to provide thin route boundaries, while TanStack React
Query owns Goal server state and mutation lifecycles. Users can create and edit
Goals, choose optional schedules and rewards, archive or restore Goals, and
confirm abandonment. This Goal management delivery is tracked under
[#43](https://github.com/matmrozdev/reward-goals/issues/43).

## Dashboard ownership

Dashboard requests, query keys, server-state hooks, mapping utilities, and
business-specific presentation live under `src/features/dashboard`. The screen
requests a summary for the device's local date and IANA time zone, presents
scheduled Goals and the nearest locked Reward, and reuses Goal-owned mutations
to record or undo progress. Loading, failure, empty, and mutation states remain
mobile presentation concerns; ownership, validation, lifecycle transitions, and
stored progress remain authoritative on the API. This delivery is tracked under
[#63](https://github.com/matmrozdev/reward-goals/issues/63),
[#64](https://github.com/matmrozdev/reward-goals/issues/64), and
[#65](https://github.com/matmrozdev/reward-goals/issues/65).

## Product experience

The mobile experience should keep the core loop legible:

```text
Choose a goal -> take action -> record progress -> understand status -> receive feedback
```

This is a conceptual flow, not a commitment to unreleased screens or detailed reward mechanics.
