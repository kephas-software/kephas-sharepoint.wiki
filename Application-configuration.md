# Application configuration

The configuration files are stored in the `Config` sub directory of the application. They may come with some preset values, but they will typically require editing, either manually or through the commands within the application.

Their structure is the common [JSON](https://en.wikipedia.org/wiki/JSON) format, and for each purpose there will be a specific file containing the required settings.

## Setting up document fields


## _sharePointSettings.json_ file

### Purpose
Contains the Microsoft SharePoint Online connection information and default settings applied to all sources, folders, and accounts.

* `siteUrl`: the URL to the Microsoft SharePoint site. It has a typical form of `https://<mytenant>.sharepoint.com/sites/<mysite>`.
* `userName`: the Azure AD account of the user connecting to the Microsoft SharePoint site. This user should have read-write permissions for all the target libraries/lists where the documents should be stored.
* `userEncryptedPassword`: the encrypted password of the user configured above. Check the [encrypt command](Text-encryption) for more information about how to get an encrypted password.
* `userPassword`: the plain password of the user configured above.
  * **Avoid using this value in the long run, use it only for the initial connection testing and, after that, switch to the encrypted password.**
  * Do not use both `userPassword` and `userEncryptedPassword` settings at the same time. Even though the application will not complain, it is not ensured that a specific setting is used.
* `defaults`: section containing document related settings, applied to all sources.
  * `maxFileSize`: the maximum size in bytes of the documents accepted for upload. Default value: 10485760 (10 MB).
  * `library`: the default library where the documents should be uploaded. If a source does not specify a target library, this value is used for document upload. Default value: Unsorted.
  * `syncIdField`: The name of the list field/column storing the internal synchronization ID. Type: one-line text. Default value: SyncID.
  * `syncToolField`: The name of the list field/column storing the ID and version of the application that uploaded/synchronized the document. Used for informational purposes. Type: one-line text. Default value: SyncTool.
  * `textContentField`: The name of the list field/column storing the extracted text from the uploaded document. For documents needing OCR, this is the place where the extracted text will be stored, to enable full-text search over the documents. Type: multi-line text. Default value: TextContent.
  * `originalNameField`: The name of the list field/column storing the original file name. Type: one-line text. Default value: OriginalName.
  * `parentIdField`: The name of the list field/column storing the SyncID of the container document. A typical case are mail messages, where the extracted attachments hold a reference to the container message. Type: one-line text. Default value: ParentID.

### Example

```JSON
{
    "siteUrl": "https://<mytenant>.sharepoint.com/sites/<mysite>",
    "userName": "<user@my-tenant.com>",
    "userPassword": "<user-password>",
    "userEncryptedPassword": "<some-long-text-containing-the-encrypted-password>",
    "defaults": {
        "maxFileSize": 10485760,
        "library": "Unsorted",
        "syncIdField": "SyncID",
        "syncToolField": "SyncTool",
        "textContentField": "TextContent",
        "originalNameField": "OriginalName",
        "parentIdField": "ParentID",
        "fields": {
            "AnotherField": "<another-field-value>",
        }
    }
}
```

## _idGeneratorSettings.json_ file

### Purpose
Internal application settings, please do not modify or delete.

## Final considerations

> Warning: All configured libraries/lists and fields in Microsoft SharePoint must be created and with proper permissions assigned at the time of their use. Currently, the application does not create missing items.

> Warning: do not rename or delete the configuration files, as the results are unpredictable!

> Note: make sure that the user starting the application has read-write access to the `Config` sub directory.

> Administrative issues: it is a good practice to make backups of the configuration folder, especially when installing application updates.