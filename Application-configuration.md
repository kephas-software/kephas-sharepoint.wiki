# Application configuration

The configuration files are stored in the `Config` sub directory of the application. They may come with some preset values, but they will typically require editing, either manually or through the commands within the application.

Their structure is the common [JSON](https://en.wikipedia.org/wiki/JSON) format, and for each purpose there will be a specific file containing the required settings.

## `sharePointSettings.json`

### Purpose
Contains the Microsoft SharePoint Online connection information and default settings applied to all sources, folders, and accounts.

* `siteUrl`: the URL to the Microsoft SharePoint site. It has a typical form of `https://<mytenant>.sharepoint.com/sites/<mysite>`.
* `userName`: the Azure AD account of the user connecting to the Microsoft SharePoint site. This user should have read-write permissions for all the target libraries/lists where the documents should be stored.
* `userEncryptedPassword`: the encrypted password of the user configured above. Check the [encrypt command](Text-encryption) for more information about how to get an encrypted password.
* `userPassword`: the plain password of the user configured above.
  * **Avoid using this value in the long run, use it only for the initial connection testing and, after that, switch to the encrypted password.**
  * Do not use both `userPassword` and `userEncryptedPassword` settings at the same time. Even though the application will not complain, it is not ensured that a specific setting is used.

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
            "MyField": "<my-field-value>",
            "AnotherField": "<another-field-value>",
        }
    }
}
```

## `idGeneratorSettings.json`

### Purpose
Internal application settings, please do not modify or delete.

## Final considerations

> Warning: do not rename or delete the configuration files, as the results are unpredictable!

> Note: make sure that the user starting the application has read-write access to the `Config` sub directory.

> Administrative issues: it is a good practice to make backups of the configuration folder, especially when installing application updates.