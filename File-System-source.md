# File System Source

The most simple way of uploading documents to Microsoft SharePoint is to configure one or more source folders from which the containing documents are uploaded to Microsoft SharePoint.

The application lets you define multiple folders

## Example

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