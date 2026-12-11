# Data Model: Document Upload and Management

## Document

Represents an uploaded file and its metadata.

| Field | Type | Rules |
|---|---|---|
| DocumentId | integer | Primary key; auto-increment |
| Title | string(255) | Required; 1-255 characters |
| Description | string(2000) | Optional |
| Category | string(100) | Required; predefined text value |
| OriginalFileName | string(255) | Required; display and audit only; never used as storage path |
| FilePath | string(500) | Required for approved content; relative storage path |
| FileSizeBytes | long | Required; 1-25 MB |
| FileType | string(255) | Required MIME type |
| UploadedByUserId | integer | Required foreign key to User |
| ProjectId | integer? | Optional foreign key to Project |
| TaskId | integer? | Optional foreign key to TaskItem |
| Status | enum/text | PendingReview, Approved, Rejected |
| UploadedAtUtc | datetime | Required |
| UpdatedAtUtc | datetime | Required |

Indexes: UploadedByUserId, ProjectId, TaskId, Category, Status, UploadedAtUtc.

Relationships:
- Many Documents to one User (uploader).
- Many Documents to zero or one Project.
- Many Documents to zero or one TaskItem.
- One Document to many DocumentShares and DocumentActivities.

## DocumentShare

Represents a direct or department share.

| Field | Type | Rules |
|---|---|---|
| DocumentShareId | integer | Primary key |
| DocumentId | integer | Required document foreign key |
| SharedByUserId | integer | Required grantor foreign key |
| SharedWithUserId | integer? | Mutually exclusive with Department |
| Department | string(100)? | Mutually exclusive with SharedWithUserId |
| SharedAtUtc | datetime | Required |

Indexes: DocumentId, SharedWithUserId, Department.

Validation:
- Exactly one recipient type MUST be set.
- Department shares use the existing department claim/database value.
- Duplicate active shares for the same recipient MUST be prevented.

## DocumentActivity

Records document audit events.

| Field | Type | Rules |
|---|---|---|
| DocumentActivityId | integer | Primary key |
| DocumentId | integer? | Optional retained reference; null allowed if record cleanup sequencing requires it |
| ActorUserId | integer | Required user foreign key |
| Action | string(50) | Upload, Download, Preview, Update, Replace, Delete, Share, Unshare, Approve, Reject |
| Outcome | string(20) | Success or Denied |
| Details | string(1000) | Optional non-sensitive detail |
| OccurredAtUtc | datetime | Required |

Indexes: DocumentId, ActorUserId, Action, OccurredAtUtc.

Retention: Records are retained for at least 90 days; an administrator/report process may purge expired records.

## State Transitions

```text
PendingReview -> Approved
PendingReview -> Rejected
Rejected -> PendingReview (owner corrects metadata and resubmits)
Approved -> Approved (metadata updates or file replacement)
Approved -> Deleted (confirmed permanent delete)
```

## Category Values

- Project Documents
- Team Resources
- Personal Files
- Reports
- Presentations
- Other

## Authorization Rules

- Personal document: uploader or direct share or Administrator audit access, subject to normal review approval.
- Project document: uploader, project manager, project member, direct share, department share, or Administrator audit access.
- Edit metadata/replacement: uploader for their own document.
- Delete: uploader or Project Manager for documents associated with that project.
- Download/preview: only an authorized user and only if status is Approved.
- Quarantine administration: Administrator only.
