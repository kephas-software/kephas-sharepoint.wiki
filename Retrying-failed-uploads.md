## Retry command

* Start the application. Make sure you are not in the `setup` mode.
* Issue the command `retry`.
  * Optionally, you can provide a `source` parameter, in this form: `retry source="<source name>"`, where `<source name>` should be replaced with the actual source that should retry the upload of failed documents, like `File system` or `Exchange`.

The documents moved to the special failed folder are restored to their original location and the upload rescheduled.

> After the command completes it does not mean that the documents are uploaded, but that the documents were restored and rescheduled for upload. The actual upload will occur at a later time.