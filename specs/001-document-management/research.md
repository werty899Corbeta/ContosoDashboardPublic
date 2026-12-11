# Phase 0 Research: Document Upload and Management

## Decisions

### 1. Framework and architecture
- **Decision**: Implement as a new layered feature within the existing ASP.NET Core 10 Blazor Server application, using EF Core 8 and SQL Server LocalDB.
- **Rationale**: This is already the repository's runtime and architecture. Keeping entities, services, Razor pages, and database context consistent minimizes migration risk.
- **Alternatives considered**: Separate API or new frontend project; rejected because it would add unnecessary projects and contradict the existing architecture.

### 2. Storage abstraction
- **Decision**: Define `IFileStorageService` and implement `LocalFileStorageService` using local `System.IO` operations. Store files outside `wwwroot` under `AppData/uploads/{userId}/{projectId-or-personal}/{guid}.{safeExtension}`.
- **Rationale**: The interface preserves cloud migration, while local storage satisfies offline training requirements and prevents web-direct access.
- **Alternatives considered**: Storing files in `wwwroot`; rejected because direct access bypasses authorization. Storing Azure Blob immediately; rejected because it violates offline requirements and adds dependencies.

### 3. Upload workflow and consistency
- **Decision**: Validate metadata and file, authorize project access, generate a GUID path, save the file, then create the document metadata record. Treat storage failure and database failure explicitly; remove a stored file if database persistence fails.
- **Rationale**: The sequence prevents orphaned records and duplicate paths while keeping cleanup simple.
- **Alternatives considered**: Database record first and file second; rejected because it creates orphaned records. File first without cleanup; rejected because failures leave orphaned files.

### 4. Authorization model
- **Decision**: Enforce access in `DocumentService` and again in download/preview endpoints. Owners, project managers for project documents, project members, and explicitly shared users/departments may receive access according to document rules.
- **Rationale**: Defense in depth prevents both UI leakage and direct endpoint access.
- **Alternatives considered**: UI-only checks or only Razor authorization attributes; rejected because they do not protect direct requests or service callers.

### 5. Share model
- **Decision**: Represent shares with individual `DocumentShare` rows and department shares using the department string. Department claims must be added to login. A recipient is authorized when named directly or has the document department's matching department claim/database department.
- **Rationale**: Existing user departments provide a simple department-based group mechanism without a separate team entity.
- **Alternatives considered**: New team entity and role-group sharing; rejected as out of scope and more complex than the current model.

### 6. Quarantine workflow
- **Decision**: Store uploaded content under quarantine state and require an Administrator to approve or reject it. Approved documents become available; rejected documents are hidden and can be corrected and resubmitted by the owner.
- **Rationale**: This is a manual quarantine review workflow that works offline and satisfies the clarification without requiring an external scanner.
- **Alternatives considered**: External scanner or local executable; deferred because the clarified workflow is manual and no scanner implementation was specified.

### 7. Data and indexes
- **Decision**: Use integer `DocumentId`, `DocumentShareId`, and `DocumentActivityId` keys. Store category text. Add indexes for uploader, project, category, task, status, upload date, and audit-document retention queries.
- **Rationale**: These conventions match existing entities and support list/search performance for up to 500 documents.
- **Alternatives considered**: GUID keys or integer category enum; rejected by repository constraints and stakeholder simplicity requirements.

### 8. Audit retention
- **Decision**: Retain document activity for at least 90 days. Provide a planned purge query by timestamp rather than implementing a background retention service in the initial feature unless needed.
- **Rationale**: It meets the clarification while keeping the offline training implementation simple.
- **Alternatives considered**: Permanent audit retention or 7-year retention; rejected as over-scope and conflicting with the 90-day decision.

### 9. Notifications
- **Decision**: Use the existing `Notification` entity and `INotificationService` for share and project-document events.
- **Rationale**: Reuses existing in-app notification behavior and avoids a parallel notification model.
- **Alternatives considered**: Email or external message bus; rejected because the feature requires in-app notifications and the repository is offline-first.

### 10. Blazor upload handling
- **Decision**: Read `IBrowserFile` metadata before opening streams, copy to `MemoryStream`, clear the file reference, and use `@key` on `InputFile` after successful upload. Keep per-file validation and result reporting.
- **Rationale**: This avoids disposal and reused-file issues in Blazor Server.
- **Alternatives considered**: Streaming directly to disk from `IBrowserFile`; rejected because of the stakeholder's specified memory-stream pattern and Blazor lifecycle behavior.
