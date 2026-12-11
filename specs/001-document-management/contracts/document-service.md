# Document Feature Service Contract

## IFileStorageService

```text
UploadAsync(Stream fileStream, string relativePath, string contentType)
DeleteAsync(string relativePath)
DownloadAsync(string relativePath)
GetUrlAsync(string relativePath, TimeSpan expiration)
```

All implementations MUST use relative, provider-portable paths and MUST NOT use a user-provided file name as a storage path.

## IDocumentService

Core operations:

- UploadDocumentAsync(currentUserId, uploadRequest, stream)
- GetMyDocumentsAsync(currentUserId, filters)
- SearchDocumentsAsync(currentUserId, searchRequest)
- GetProjectDocumentsAsync(currentUserId, projectId)
- GetTaskDocumentsAsync(currentUserId, taskId)
- DownloadDocumentAsync(currentUserId, documentId)
- PreviewDocumentAsync(currentUserId, documentId)
- UpdateMetadataAsync(currentUserId, documentId, metadata)
- ReplaceFileAsync(currentUserId, documentId, stream, fileMetadata)
- DeleteDocumentAsync(currentUserId, documentId)
- ShareDocumentAsync(currentUserId, documentId, recipient)
- RemoveShareAsync(currentUserId, shareId)
- ApproveDocumentAsync(administratorUserId, documentId)
- RejectDocumentAsync(administratorUserId, documentId, reviewReason)
- ResubmitDocumentAsync(ownerUserId, documentId, metadata)

## Authorization outcomes

- `Authorized`: operation proceeds.
- `NotFound`: resource does not exist or is hidden from the requester.
- `Forbidden`: requester is known but lacks permission.
- `InvalidRequest`: metadata, file type, size, recipient, or state is invalid.
- `Conflict`: operation is not allowed in the current quarantine/lifecycle state.

## HTTP/download contract

The application SHOULD expose a protected download/preview endpoint through ASP.NET Core routing.

- Downloads require authentication.
- Preview requires authentication and an approved PDF or image document.
- Endpoint operations use `DocumentId`, never a raw storage path.
- Unauthorized requests return the application's access-denied behavior without leaking document existence.
- Files are returned with safe content type and download disposition only after service authorization.

## Notification contract

On successful project-document upload or share:

- Create an in-app notification for each authorized project member or direct/department recipient as applicable.
- Avoid duplicate notifications for one recipient.
- Store the notification without required external email or cloud integration.
