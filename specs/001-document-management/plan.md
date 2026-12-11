# Implementation Plan: Document Upload and Management

**Branch**: `main` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-document-management/spec.md`

## Summary

Add centralized document upload, browsing, search, preview, download, sharing, task/dashboard integration, quarantine review, audit reporting, and permanent deletion to ContosoDashboard. The implementation will remain offline-first and extend the existing Blazor Server, EF Core, SQL Server LocalDB, claims, and service-layer architecture. Files will be stored outside `wwwroot` behind an `IFileStorageService`, with a local implementation and authorization enforced in document services and protected endpoints.

## Technical Context

**Language/Version**: C# on .NET 10  
**Primary Dependencies**: ASP.NET Core Blazor Server, EF Core 8 packages, SQL Server LocalDB, existing cookie authentication and notification services  
**Storage**: SQL Server LocalDB for metadata and audit; local filesystem under `AppData/uploads` for document content  
**Testing**: xUnit test project for service and authorization integration tests; EF Core InMemory provider for isolated unit tests  
**Target Platform**: Linux/Windows local development; web browser for Blazor UI  
**Project Type**: Single ASP.NET Core web application  
**Performance Goals**: 25 MB upload in 30 seconds; lists in 2 seconds for 500 documents; search in 2 seconds; preview in 3 seconds  
**Constraints**: Offline operation, 25 MB per file, approved MIME/extension whitelist, no Azure SDK for training implementation, secure local paths, 90-day audit retention  
**Scale/Scope**: Existing training user/project dataset; up to 500 documents in list/search validation; 4 user roles and existing departments

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [x] Training-first: local storage and existing offline services cover the implementation.
- [x] Security: upload, project access, sharing, download, preview, and audit flows enforce authorization.
- [x] Testability: prioritized user stories have independent acceptance and validation scenarios.
- [x] Architecture: `IFileStorageService` isolates filesystem infrastructure from document workflows.
- [x] Compatibility: integer EF keys, existing claims, role hierarchy, project membership, and department values are retained.
- [x] Clarity: quarantine, replacement, deletion, failure cleanup, notifications, and audit behavior are specified.
- [x] Complexity: no major rewrite or new application project is planned; only feature entities, services, pages, and one download endpoint are added.

## Project Structure

### Documentation (this feature)

```text
specs/001-document-management/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   └── document-service.md
└── tasks.md
```

### Source Code (repository root)

```text
ContosoDashboard/
├── Data/
│   └── ApplicationDbContext.cs
├── Models/
│   ├── Document.cs
│   ├── DocumentShare.cs
│   └── DocumentActivity.cs
├── Services/
│   ├── IFileStorageService.cs
│   ├── LocalFileStorageService.cs
│   ├── IDocumentService.cs
│   └── DocumentService.cs
├── Pages/
│   ├── Documents.razor
│   ├── ProjectDetails.razor
│   ├── Tasks.razor
│   ├── Index.razor
│   └── Login.cshtml.cs
├── Program.cs
└── ContosoDashboard.csproj

tests/
├── ContosoDashboard.Tests/
│   ├── DocumentAuthorizationTests.cs
│   ├── DocumentUploadTests.cs
│   └── ContosoDashboard.Tests.csproj
```

**Structure Decision**: Keep the feature inside the existing `ContosoDashboard` web project and add a dedicated xUnit test project. This preserves the current Blazor Server architecture and avoids a repository-wide rewrite.

## Implementation Phases

### Phase 0: Research

Resolved storage abstraction, quarantine lifecycle, department sharing, 90-day audit retention, EF data conventions, authorization boundaries, notification reuse, and Blazor stream handling in `research.md`.

### Phase 1: Design

- Define Document, DocumentShare, and DocumentActivity entities in `data-model.md`.
- Define storage and document service contracts in `contracts/document-service.md`.
- Define end-to-end validation in `quickstart.md`.
- Update EF Core DbContext and login department claims during implementation.
- Add a protected document download/preview route that resolves `DocumentId` and delegates authorization to the document service.

## Constitution Check (Post-Design)

- [x] Offline/local storage remains the default.
- [x] Authorized access is specified at both service and endpoint boundaries.
- [x] Search, list, upload, preview, and quota targets remain measurable.
- [x] No cloud SDK or external malware service is introduced in the training implementation.
- [x] Existing identity claims and Department values are extended, not replaced.
- [x] Approved, PendingReview, Rejected, replacement, deletion, and audit states are documented.
- [x] Complexity is bounded to existing project conventions and a small test project.

## Complexity Tracking

No constitution violations require exceptions. The quarantine workflow and audit model add required lifecycle and reporting entities rather than introducing a separate application or storage architecture.
