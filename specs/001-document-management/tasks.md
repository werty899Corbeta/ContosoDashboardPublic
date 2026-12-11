# Tasks: Document Upload and Management

**Input**: Design documents from `/specs/001-document-management/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Initialize the document feature project structure and test infrastructure

- [ ] T001 Create document feature directories for models, services, pages, and tests in `ContosoDashboard/` and `tests/ContosoDashboard.Tests/`
- [ ] T002 [P] Add an xUnit test project at `tests/ContosoDashboard.Tests/ContosoDashboard.Tests.csproj` with EF Core InMemory test dependencies
- [ ] T003 [P] Configure the local upload root in `ContosoDashboard/appsettings.json` and `ContosoDashboard/appsettings.Development.json`
- [ ] T004 [P] Register placeholder document feature namespaces and imports in `ContosoDashboard/Shared/_Imports.razor`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before any user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T005 Create `ContosoDashboard/Models/Document.cs` with integer key, metadata, status, project, task, uploader, and validation rules
- [ ] T006 [P] Create `ContosoDashboard/Models/DocumentShare.cs` with direct-user and department recipient fields
- [ ] T007 [P] Create `ContosoDashboard/Models/DocumentActivity.cs` with action, outcome, actor, document, timestamp, and details fields
- [ ] T008 Register `Documents`, `DocumentShares`, and `DocumentActivities` and configure relationships/indexes in `ContosoDashboard/Data/ApplicationDbContext.cs`
- [ ] T009 [P] Add the Department claim to login claims in `ContosoDashboard/Pages/Login.cshtml.cs`
- [ ] T010 Create `ContosoDashboard/Services/IFileStorageService.cs` with upload, delete, download, and URL operations
- [ ] T011 Create `ContosoDashboard/Services/LocalFileStorageService.cs` with GUID-safe paths outside `wwwroot` and local filesystem operations
- [ ] T012 Create `ContosoDashboard/Services/IDocumentService.cs` for upload, browse, download, edit, share, quarantine, and audit operations
- [ ] T013 Register file-storage and document services in `ContosoDashboard/Program.cs`
- [ ] T014 Add protected document download and preview routing in `ContosoDashboard/Program.cs` or a dedicated controller/page endpoint
- [ ] T015 [P] Add approved file type, 25 MB size, category, and metadata validation helpers in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T016 [P] Add document authorization helpers for owner, project member, project manager, direct share, department share, and administrator access in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T017 [P] Add document activity logging helpers with 90-day retention support in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: Foundation ready - user story implementation can now begin

---

## Phase 3: User Story 1 - Upload and Organize Documents (Priority: P1) MVP

**Goal**: Allow authorized users to upload, quarantine, associate, and list their documents securely

**Independent Test**: Upload supported and rejected files, verify quarantine, metadata, project association, and My Documents results

### Tests for User Story 1

- [ ] T018 [P] [US1] Create upload validation tests in `tests/ContosoDashboard.Tests/DocumentUploadTests.cs`
- [ ] T019 [P] [US1] Create service authorization tests for upload and project membership in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`
- [ ] T020 [P] [US1] Create orphan-prevention and rollback tests for storage/database failures in `tests/ContosoDashboard.Tests/DocumentUploadTests.cs`

### Implementation for User Story 1

- [ ] T021 [P] [US1] Implement GUID-based upload paths and quarantine storage in `ContosoDashboard/Services/LocalFileStorageService.cs`
- [ ] T022 [US1] Implement upload validation and project authorization in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T023 [US1] Implement save-file then persist-metadata rollback behavior in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T024 [US1] Implement PendingReview, Approved, and Rejected document lifecycle operations in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T025 [US1] Implement administrator quarantine approval and rejection actions in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T026 [US1] Implement rejected-document resubmission by the owner in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T027 [US1] Create the upload and My Documents page in `ContosoDashboard/Pages/Documents.razor`
- [ ] T028 [US1] Implement Blazor MemoryStream upload handling and `@key` reset in `ContosoDashboard/Pages/Documents.razor`
- [ ] T029 [US1] Add category, project, description, tags, and progress/error UI to `ContosoDashboard/Pages/Documents.razor`
- [ ] T030 [US1] Add My Documents sorting and filtering queries to `ContosoDashboard/Services/DocumentService.cs`
- [ ] T031 [US1] Add navigation entry for Documents in `ContosoDashboard/Shared/NavMenu.razor`
- [ ] T032 [US1] Log upload, approval, rejection, and resubmission activities in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: User Story 1 delivers upload, quarantine, and My Documents independently

---

## Phase 4: User Story 2 - Browse, Search, and Download Documents (Priority: P1)

**Goal**: Provide authorized browsing, filtering, sorting, search, preview, and download

**Independent Test**: Verify list, project, search, preview, and download results only include authorized documents

### Tests for User Story 2

- [ ] T033 [P] [US2] Create authorized and denied download/preview tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`
- [ ] T034 [P] [US2] Create search and filter authorization tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`

### Implementation for User Story 2

- [ ] T035 [US2] Implement authorized My Documents and project document queries in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T036 [US2] Implement title, description, tag, uploader, and project search in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T037 [US2] Implement category, project, date, title, size, and upload-date sorting/filtering in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T038 [US2] Implement authorized download streaming in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T039 [US2] Implement authorized PDF and image preview behavior in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T040 [US2] Add protected download and preview endpoint handling in `ContosoDashboard/Program.cs`
- [ ] T041 [US2] Add document table, search, filters, download, and preview controls to `ContosoDashboard/Pages/Documents.razor`
- [ ] T042 [US2] Add project document listing to `ContosoDashboard/Pages/ProjectDetails.razor`
- [ ] T043 [US2] Log download and preview activity in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: User Story 2 delivers authorized browsing and retrieval independently

---

## Phase 5: User Story 3 - Manage and Share Documents (Priority: P2)

**Goal**: Allow owners and project managers to edit, replace, delete, and share documents securely

**Independent Test**: Verify metadata editing, file replacement, confirmed deletion, department/user sharing, and recipient visibility

### Tests for User Story 3

- [ ] T044 [P] [US3] Create metadata, replacement, and deletion authorization tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`
- [ ] T045 [P] [US3] Create direct-user and department share tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`

### Implementation for User Story 3

- [ ] T046 [US3] Implement metadata editing for document owners in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T047 [US3] Implement owner file replacement with validation and rollback in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T048 [US3] Implement owner and project-manager confirmed permanent deletion in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T049 [US3] Implement direct-user and department share creation/removal in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T050 [US3] Implement Shared with Me filtering and authorization in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T051 [US3] Add share selection and management controls to `ContosoDashboard/Pages/Documents.razor`
- [ ] T052 [US3] Add confirmation dialogs for replacement and deletion to `ContosoDashboard/Pages/Documents.razor`
- [ ] T053 [US3] Create share and project-document in-app notifications using `ContosoDashboard/Services/NotificationService.cs`
- [ ] T054 [US3] Log metadata, replacement, deletion, share, and unshare actions in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T055 [US3] Prevent orphaned metadata and files during deletion/replacement failures in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: User Story 3 delivers document management and sharing independently

---

## Phase 6: User Story 4 - Connect Documents to Tasks and Dashboard (Priority: P3)

**Goal**: Surface attached documents in tasks and recent documents in the dashboard

**Independent Test**: Upload or attach from a task and verify project inheritance, task visibility, recent documents, and counts

### Tests for User Story 4

- [ ] T056 [P] [US4] Create task-document association tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`
- [ ] T057 [P] [US4] Create recent-document and document-count tests in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`

### Implementation for User Story 4

- [ ] T058 [US4] Implement task-document attachment and project inheritance in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T059 [US4] Add task document upload and document list UI to `ContosoDashboard/Pages/Tasks.razor`
- [ ] T060 [US4] Add recent-five and document-count queries to `ContosoDashboard/Services/DashboardService.cs`
- [ ] T061 [US4] Add Recent Documents and document count cards to `ContosoDashboard/Pages/Index.razor`
- [ ] T062 [US4] Notify project members when an approved document is added to their project in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T063 [US4] Log task attachment activities in `ContosoDashboard/Services/DocumentService.cs`

**Checkpoint**: User Story 4 delivers task and dashboard integration independently

---

## Phase 7: Reporting and Cross-Cutting Concerns

**Purpose**: Complete audit reporting and cross-story security, performance, and documentation work

- [ ] T064 [P] Add administrator document-type, uploader, and access report queries in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T065 [P] Add administrator report UI in `ContosoDashboard/Pages/Documents.razor` or a dedicated administrator page
- [ ] T066 [P] Add scheduled or on-demand purge of DocumentActivity records older than 90 days in `ContosoDashboard/Services/DocumentService.cs`
- [ ] T067 [P] Add security hardening tests for denied direct endpoint access and role boundaries in `tests/ContosoDashboard.Tests/DocumentAuthorizationTests.cs`
- [ ] T068 [P] Verify upload, list, search, preview, and download performance targets in `specs/001-document-management/quickstart.md`
- [ ] T069 Update the feature runbook and validation steps in `specs/001-document-management/quickstart.md`
- [ ] T070 [P] Add EF Core migration or EnsureCreated-compatible schema setup in `ContosoDashboard/Data/ApplicationDbContext.cs`
- [ ] T071 Run `dotnet build ContosoDashboard/ContosoDashboard.csproj` and resolve build errors
- [ ] T072 Run `dotnet test tests/ContosoDashboard.Tests/ContosoDashboard.Tests.csproj`
- [ ] T073 Run the documented manual quickstart validation in `specs/001-document-management/quickstart.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately.
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories.
- **User Stories (Phase 3+)**: Depend on Foundational completion; US1 and US2 share document content infrastructure but remain independently testable.
- **Reporting (Phase 7)**: Depends on all selected user stories and foundational audit infrastructure.

### User Story Dependencies

- **US1 (P1)**: Starts after Foundational; no dependency on other stories.
- **US2 (P1)**: Starts after Foundational and uses US1 upload/list entities; browse/download is independently testable with seed documents.
- **US3 (P2)**: Starts after US1 data entities and can integrate with US2 access rules.
- **US4 (P3)**: Depends on US1 entities and existing task/dashboard pages.

### Within Each User Story

- Security and authorization tests precede implementation where included.
- Models before services.
- Services before pages and endpoints.
- Core implementation before notification/report integration.
- Story checkpoint must pass before starting the next priority.

## Parallel Execution Examples

### User Story 1

- T018-T020 test tasks can run together.
- T021 and T029 can proceed in separate files after foundational entities exist.
- T027-T029 page work can proceed independently of storage implementation only after interface contracts exist.

### User Story 2

- T033-T034 authorization/search tests can run together.
- T041 and T042 UI tasks can run in parallel after service contracts are stable.

### User Story 3

- T044-T045 test tasks can run together.
- T051 and T052 UI tasks can run in parallel after T049 metadata/share service behavior exists.

### User Story 4

- T056-T057 tests can run together.
- T059 and T061 UI tasks can run in parallel after service queries are available.

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational.
3. Complete Phase 3: User Story 1.
4. Stop and validate upload, quarantine, rollback, and My Documents independently.
5. Deploy/demo the MVP if ready.

### Incremental Delivery

1. Deliver US1 upload and quarantine.
2. Add US2 browse, search, preview, and download.
3. Add US3 management and sharing.
4. Add US4 task and dashboard integration.
5. Finish reporting and cross-cutting validation.

### Parallel Team Strategy

- Developer A: Foundational data/storage/service work.
- Developer B: User Story 1 and US2 UI/security.
- Developer C: US3 sharing and US4 integrations.
