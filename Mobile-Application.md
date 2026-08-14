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

The application uses React Native, Expo, and TypeScript.

Additional libraries should be introduced only when they solve a concrete problem. The project prefers maintainability, accessible user experiences, clear state ownership, and observable failure modes over unnecessary abstraction.

## Product experience

The mobile experience should keep the core loop legible:

```text
Choose a goal -> take action -> record progress -> understand status -> receive feedback
```

This is a conceptual flow, not a commitment to unreleased screens or detailed reward mechanics.

