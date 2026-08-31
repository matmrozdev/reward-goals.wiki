# Reward Goals

Reward Goals is a full-stack mobile application focused on helping people build better habits, maintain consistency, and work towards personal goals.

The product explores how clear goals, understandable progress, and meaningful rewards can form a simple motivational system. It is also a production-oriented engineering project demonstrating deliberate mobile and backend development, API design, authentication, persistence, testing, delivery automation, and observability as those capabilities are introduced.

## Explore the Wiki

- [Product Vision and Principles](Product-Vision-and-Principles)
- [MVP](MVP)
- [Goal Domain Contract](Goal-Domain-Contract)
- [Architecture](Architecture)
- [Backend and Data](Backend-and-Data)
- [Mobile Application](Mobile-Application)
- [Authentication and Security](Authentication-and-Security)
- [Engineering Principles](Engineering-Principles)
- [Development Workflow and Roadmap](Development-Workflow-and-Roadmap)
- [Documentation Guidelines](Documentation-Guidelines)

## Technology direction

### Mobile

- React Native
- Expo
- TypeScript

### Backend

- NestJS
- TypeScript
- Prisma
- PostgreSQL

### Infrastructure

- Docker
- GitHub Actions

The technology stack may evolve as the project develops.

## Current status

The functional Reward Goals MVP is complete and the project remains under active
development toward release readiness. The repository contains the Expo/React
Native mobile application and NestJS API in a pnpm workspace, with Prisma,
PostgreSQL, Docker-based local infrastructure, and the end-to-end authentication
foundation implemented. The
[MVP Goal domain contract](Goal-Domain-Contract) is finalized, and user-owned
Goal management is implemented across the authenticated API, real-database
integration coverage, and mobile list, detail, creation, editing, archival, and
abandonment experiences. The authenticated Dashboard now presents the user's
local-day Goal schedule and nearest Reward progress from server-owned data, and
supports recording or undoing count progress. Broader Progress & Rewards
mechanics remain planned separately.

Development is organized through GitHub Issues, milestones, feature branches, pull requests, and automated checks. Detailed implementation work belongs in [GitHub Issues](https://github.com/matmrozdev/reward-goals/issues); this Wiki stays intentionally high-level.

## Repository

- [Source code](https://github.com/matmrozdev/reward-goals)
- [Issues](https://github.com/matmrozdev/reward-goals/issues)
- [Pull requests](https://github.com/matmrozdev/reward-goals/pulls)
