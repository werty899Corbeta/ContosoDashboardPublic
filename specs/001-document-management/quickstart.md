# Quickstart: Document Upload and Management

## Prerequisites

- .NET 10 SDK
- SQL Server LocalDB on the training machine
- The ContosoDashboard application dependencies restored

## Start the application

```text
cd ContosoDashboard
dotnet run
```

Open the local HTTPS URL printed by `dotnet run`, then log in with one of the existing mock users.

## Validate upload

1. Log in as Ni Kang.
2. Open the Documents page.
3. Select a PDF or image under 25 MB.
4. Enter a title and category.
5. Optionally associate the document with a project.
6. Submit the upload.

Expected:
- The upload is shown as pending quarantine review.
- The file is not available to normal users until approved.
- Success and error messages identify the outcome.

## Validate administrator approval

1. Log out and log in as System Administrator.
2. Open the quarantine/administration view.
3. Approve or reject the uploaded document.

Expected:
- Approved documents become visible to authorized users.
- Rejected documents are hidden and the owner can correct metadata and resubmit.

## Validate browsing

1. Log in as a project member or project manager.
2. Open My Documents or Project Documents.
3. Sort and filter the list.
4. Search by title, description, tags, uploader, or project.

Expected:
- Up to 500 documents load within 2 seconds in the training environment.
- Search returns authorized results within 2 seconds.
- Unauthorized documents do not appear.

## Validate download and preview

1. Open an approved PDF or image.
2. Preview it if supported.
3. Download it.

Expected:
- PDF/image preview loads within 3 seconds.
- Direct endpoint requests are denied for unauthorized users.
- Download and preview actions create audit entries.

## Validate sharing

1. Log in as a document owner.
2. Share an approved document with a user or Engineering department.
3. Log in as a recipient.

Expected:
- The recipient receives an in-app notification.
- The document appears in Shared with Me.
- Department and direct share access are revoked correctly when a share is removed.

## Validate editing and deletion

1. Edit a document owned by the current user.
2. Replace an approved file with a valid file.
3. Choose delete and confirm.

Expected:
- Metadata updates appear in list/search views.
- Replacement validation and audit behavior succeed.
- The file and document record are permanently removed after confirmation.

## Validate task and dashboard integration

1. Open an assigned task and attach or upload a document.
2. Open the dashboard.

Expected:
- The document inherits the task project association.
- The task displays attached documents for authorized users.
- The dashboard shows up to five recent documents and the document count.

## Validation failures

Stop and investigate if:
- a file is accessible without authorization;
- a rejected or pending file is downloadable;
- a file record remains after storage failure;
- more than 25 MB or an unsupported file is accepted;
- audit entries are missing;
- the Department claim is unavailable for department sharing.
