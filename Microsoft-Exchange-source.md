# Microsoft Exchange Source

The application offers also the possibility of uploading mail messages with their attachments to Microsoft SharePoint. For this purpose, multiple mail accounts may be configured as document sources.

During the time the source is active, it scans for new emails in the indicated accounts and folders and uploads them to the configured Microsoft SharePoint libraries/lists. Uploaded mail messages are moved to the configured archive folder, while messages which failed to upload are moved to the configured failed folder.

Uploaded messages receive as name a truncated subject (max. 100 characters), to which a unique ID is appended. This is by design, as uploading messages with the same subject should not overwrite/add a new version to the same message. Additionally, each attachment matching the configured pattern will be uploaded as a separate file having as name the name of the uploaded message with the name of the attached file appended to it. This is by design, as in this way the message with its attachments are subsequent records in the SharePoint list. Nevertheless, the original subject and attachment name are saved in the [configured OriginalName field](Application-configuration#sharepointsettingsjson-file).

## _exchangeSettings.json_ file

### Purpose
Contains the source added fields and the folder list configuration.
* `fields`: A list of fields to be applied to all uploaded documents in the configured folders.
* `syncFolders`: An array of folder configurations. For each folder, the following options are available:
  * `path`: Required. The path to the folder.
  * `library`: The library where the documents retrieved from this folder should be uploaded. If not provided, the library indicated in the [global settings file](Application-configuration#sharepointsettingsjson-file) is used.
  * `filePattern`: Filter to upload only certain files. If not provided, all files are considered. The pattern is the typical operating system pattern. Example: `"filePattern": "*.pdf"` will include only PDF files.
  * `recursive`: Indicates whether the documents folder should include all sub folders at any level. Default value: `false`.
    * Note `.archive` and `.failed` sub folders are ignored.
  * `preserveOriginalName`: Flag used to control the name of the uploaded file. If `false`, the file name receives an ID added between the file name and file extension prior to uploading, so that file names are unique in SharePoint. Default value: `false`.
  * `fields`: A list of fields to be applied to all uploaded documents in this folder.

### Example

```JSON
{
    "fields": {
        "Source": "Scan",
        "RequireOCR": false
    },
    "syncFolders": [
        {
            "path": "D:\\Temp\\ToSyncScan"
        },
        {
            "path": "D:\\Temp\\ToSyncUnknown",
            "recursive": true,
            "library": "Unsorted",
            "fields": {
                "Source": "Unknown",
                "RequireOCR": true
            }
        }
    ]
}
```

## Final considerations

> Make sure that the user starting the application has read-write permissions for the configured folders, otherwise the application will not be able to work properly.

> Please provide rooted directory names, as relative specified directories may lead to unpredictable results, depending from which current directory the application is started.