<!-- 
Sync Impact Report
Version change: None -> 1.0.0
Modified principles: 
- N/A (Initial constitution)
Added sections: Technology Stack, Architecture, Testing Strategy
Removed sections: None
Templates requiring updates: 
- .specify/templates/plan-template.md (✅ updated)
- .specify/templates/tasks-template.md (✅ updated)
Follow-up TODOs: None
-->
# Mini-Jira Constitution

## Core Principles

### I. Technology Stack
MUST strictly adhere to the designated technology stack for all development:
- **Backend:** Node.js using the NestJS framework.
- **Frontend:** Next.js.
- **Database:** SQLite.
Rationale: Standardizing on this stack ensures consistency across the application and leverages SQLite for easier testing.

### II. Modular Monolith Architecture
The application MUST be built as a Modular Monolith.
- Each feature MUST reside in its own separate directory.
- Features MUST NOT share logic directly with each other.
- Features MUST communicate exclusively via well-defined APIs or Interfaces.
Rationale: Enforces clear boundaries, prevents spaghetti code, and allows features to remain decoupled while running in a single process.

### III. Test-First (NON-NEGOTIABLE)
Test-Driven Development (TDD) is mandatory for all logic.
- Tests MUST be written before writing the implementation logic.
- Tests MUST fail initially, then pass after implementation.
Rationale: Guarantees test coverage from the start and ensures code is designed to be testable.

## Additional Constraints

- **Data Storage:** SQLite MUST be used as the database for all features to simplify the testing environment and local setup.

## Development Workflow

- **Testing Gates:** CI/CD and review processes MUST enforce that all code has accompanying tests (TDD) and that tests pass.
- **Review Process:** Code reviews MUST verify adherence to the Modular Monolith boundaries. PRs violating these boundaries MUST be rejected.

## Governance

This Constitution supersedes all other practices. Amendments require documentation and approval.

All PRs/reviews must verify compliance with the Modular Monolith boundaries and the TDD process.

**Version**: 1.0.0 | **Ratified**: 2026-06-17 | **Last Amended**: 2026-06-17
