# bugs snippet uploaden
 Findings

 ### [medium] Read snippet attachments from their configured storage disk

 app/Livewire/Planboard/Component/ModalEmailTemplateComponent.php:275–278

 Failure: Freshdesk rejects the send before delivery. Unchecking the attachment lets the email send, but without the intended file.
 Trigger: A rendered snippet has a checked attachment stored on S3, as configured for the live Dokku beta.
 Evidence: The new merge feeds snippet media into the existing template attachment pipeline, which passes Media::getPath() to Freshdesk. That is an object key on S3, not a local file;
 FreshdeskApiRepository rejects it with file_exists() before constructing the multipart request.
 Fix: Open attachments through their owning storage disk and pass the streams and sizes to the Freshdesk client.

 ### [medium] Roll back snippet changes when an attachment upload fails

 app/Http/Controllers/EmailSnippetController.php:37–40,65–66

 Failure: The UI reports a failed save, but the snippet and any earlier successful uploads remain committed. Retrying creation hits the unique trigger constraint; retrying an update can
 duplicate files.
 Trigger: A file passes request validation but fails during storage, such as when S3 becomes unavailable during a multi-file save.
 Evidence: Both actions write the snippet before uploading files. The upload loop persists each file separately, and the catch block only reports the exception and redirects.
 Fix: Make the save atomic from the user's perspective: roll back database changes and compensate for files already written when a later upload fails.

 ### [medium] Align production upload limits with snippet validation

 app/Http/Requests/EmailSnippet/StoreEmailSnippetRequest.php:31–32

 Failure: Valid attachments are rejected before Laravel can apply the 6 MiB per-file rule.
 Trigger: An editor submits a 3 MiB PDF, or multiple smaller files whose multipart request exceeds 8 MiB, on the checked-in Dokku image.
 Evidence: The new field uses a native multipart form. Dockerfile installs php.ini-production, and docker/portal/php.ini does not override PHP's 2 MiB per-file or 8 MiB request defaults.
 PHPUnit's fake uploads bypass those limits.
 Fix: Set matching PHP limits and define an explicit total upload limit for the form.

 ### [low] Let editors discard a staged template attachment

 resources/views/livewire/planboard/configurator/emailtemplates/edit.blade.php:210–231

 Failure: An invalid staged attachment blocks saving unrelated template edits unless the editor selects a replacement or reloads and loses their edits.
 Trigger: An editor selects a file that passes Livewire's temporary upload but fails the template's 6 MiB validation, then decides to save without it.
 Evidence: The new Save path moves the selection into pendingAttachments before validating it. A new successful selection clears that queue, but cancelling the picker does not, and the
 view has no control to clear it. Previously the separate upload action could fail without blocking the template save.
 Fix: Show staged files and allow editors to remove them or clear the selection without leaving the form.