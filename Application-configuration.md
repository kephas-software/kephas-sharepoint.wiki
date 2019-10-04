# Application configuration

The configuration files are stored in the `Config` sub directory of the application. They may come with some preset values, but they will typically require editing, either manually or through the commands within the application.

Their structure is the common [JSON](https://en.wikipedia.org/wiki/JSON) format, and for each purpose there will be a specific file.

## `idGeneratorSettings.json`

### Purpose
Internal application settings, please do not modify or delete.

## Final considerations

> Warning: do not rename or delete the configuration files, as the results are unpredictable!

> Note: make sure that the user starting the application has read-write access to the `Config` sub directory.

> Administrative issues: it is a good practice to make backups of the configuration folder, especially when installing application updates.