<!--
Sync Impact Report:
- Version change: template placeholders → 1.0.0
- Modified principles: all principles defined for the first time; no prior concrete principles existed
- Added sections: Training-First Offline Architecture; Security and Authorization; Testability and Quality; Cloud-Ready Layered Design; Maintainable Incremental Delivery; Technical Constraints; Development Workflow
- Removed sections: none
- Templates requiring updates: .specify/templates/plan-template.md (✅ updated), .specify/templates/spec-template.md (✅ updated), .specify/templates/tasks-template.md (✅ updated)
- Command files requiring updates: .specify/templates/commands/*.md (not present)
- Follow-up TODOs: RATIFICATION_DATE is deferred because the original adoption date is not recorded
-->
# ContosoDashboard Constitution

## Core Principles

### I. Training-First, Offline-Capable Delivery
ContosoDashboard MUST remain usable for training without Azure subscriptions or external cloud services. Features MUST use local configuration and services unless an implementation explicitly adds an abstracted, optional integration. The application MUST be treated as a training system, not as production-ready architecture, and documentation MUST identify mock security and known limitations. This preserves low-cost, reproducible learning environments and avoids hiding infrastructure complexity behind undeclared dependencies.

### II. Security and Authorization by Default
Every protected page, service operation, and data access MUST enforce the authenticated user's permissions. The implementation MUST prevent cross-user and cross-project data access, including insecure direct object references. Uploaded files MUST remain outside web-accessible directories and MUST be served only through authorized endpoints. File names supplied by users MUST NOT be used as storage paths. These rules are non-negotiable for both existing and new features because authorization cannot be added safely only in the presentation layer.

### III. Testable, Incremental Quality
Implementation MUST begin with a clear, independently testable user story and measurable acceptance criteria. Security-critical flows, authorization boundaries, data validation, and file lifecycle operations MUST have integration or end-to-end coverage appropriate to the change. Test failures are resolved before the story is considered complete. Complexity MUST be justified in implementation plans, and work MUST be delivered in incremental user-story slices so each slice can be validated independently.

### IV. Layered Architecture and Interface Abstractions
Models, pages, services, and data access MUST retain clear responsibilities. Infrastructure choices, especially file storage and external services, MUST be exposed behind interfaces so implementations can be replaced without changing business logic or UI. The training implementation MUST remain simple and readable, while future migration code MUST not introduce cloud SDK dependencies into the existing offline workflow. This separation makes the codebase easier to teach and allows controlled migration to production services.

### V. Compatibility and Operational Clarity
New database entities and identifiers MUST follow existing application conventions unless a documented migration requires otherwise. Existing mock authentication, role hierarchy, Entity Framework Core relationships, and Blazor Server patterns MUST remain compatible across feature changes. Operations that modify or remove data MUST provide clear validation, success, and error feedback. Configuration and setup steps MUST remain deterministic and documented for an offline environment.

## Additional Constraints

- The application MUST use ASP.NET Core Blazor Server, Entity Framework Core, and SQL Server LocalDB for the training implementation.
- Features MUST work without external cloud services. Azure-ready implementations MUST remain optional migration designs until explicitly approved.
- Document and other user-uploaded files MUST be stored outside `wwwroot`, use GUID-based storage names, and follow the established user/project directory pattern.
- Uploaded files MUST be limited to approved types and configured size limits. The initial document feature MUST enforce a 25 MB maximum per file.
- Storage abstractions MUST expose upload, download, delete, and URL-generation operations without coupling UI or business services to a concrete provider.
- The application MUST preserve role-based access for Employee, Team Lead, Project Manager, and Administrator users.
- User-facing operations MUST provide clear progress and error states, and destructive actions MUST require confirmation.
- Performance claims in specifications MUST include measurable targets and test conditions rather than subjective statements alone.

## Development Workflow

- Feature work MUST start with a specification containing prioritized, independently testable user stories and measurable success criteria.
- Implementation plans MUST include a Constitution Check that records compliance or explicitly justifies a violation and the rejected simpler alternative.
- Tasks MUST be organized by user story and MUST identify exact files, dependencies, and checkpoints for independent validation.
- Authentication, authorization, IDOR protection, storage safety, metadata validation, and destructive operations MUST be reviewed for every affected feature.
- Security-sensitive changes MUST include tests that demonstrate both permitted and denied access before implementation is complete.
- Documentation MUST describe mock authentication, offline behavior, configuration, migration boundaries, and training-only limitations.
- Amendments MUST document rationale, update dependent templates, and increment the constitution version using semantic versioning.
- Pull requests and reviews MUST verify compliance with all applicable principles and record any justified exceptions.

## Governance

This constitution supersedes conflicting informal practices for repository changes. It defines the minimum rules for specifications, plans, implementations, tests, and reviews.

- **Amendment procedure**: A proposed amendment MUST identify the affected principle or section, the rationale, compatibility impact, migration plan where applicable, and dependent template updates.
- **Versioning policy**: A MAJOR version is required for removal or incompatible redefinition of principles or governance. A MINOR version is required for new principles or materially expanded requirements. A PATCH version is required for clarifications, corrections, or non-semantic refinements.
- **Compliance review**: Before implementation, plans MUST pass the Constitution Check. At final delivery, reviewers MUST verify security, testability, offline behavior, abstraction boundaries, and documentation for all changed areas.
- **Ratification record**: The original adoption date is unknown and MUST be completed with an ISO 8601 date once project history is confirmed.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Original adoption date unknown | **Last Amended**: 2026-12-11
