# File Manifest
The file manifest is where you define the files to be updated.

Example:
```json
{
    "TargetVersion": "0.0.2.0",
    "files": [
        {
            "source": "http://myrepo.com/somedll.dll",
            "destination": "somedll.dll"
        },
        {
            "source": "http://myrepo.com/test.zip",
            "destination": "C:\\some\\local\\folder\\test.zip",
            "tags" : ["static"]
        }
    ]
}
```
Example with archive. **Need to set IsArchive to "true" in your settings file.**:
Assuming update.zip contains: somedll.dll, someconfig.json
```json
{
    "TargetVersion": "0.0.2.0",
    "files": [
        {
            "source": "http://myrepo.com/update.zip",
            "destination": "update.zip",
            "tags": ["master"]
        },
        {
            "source": "somedll.dll",
            "destination": "somedll.dll",
        },
        {
            "source": "someconfig.json",
            "destination": "new_config.json",
            "tags" : ["skipExisting"]
        }
    ]
}
```

* TargetVersion: string
  * The version you want your application to be updated to using the `<major version>.<minor version>.<build number>.<revision>` format
* files: array of files to update
  * source: string
    * The source of the file, can be a path or a url
  * destination: string
    * Where the file should be placed on disk. View tags below.
  * tags: string array
    * Values available:
      * static: Defines the destination path as static; or full path. Otherwise, the path is relative to the application directory.
      * master: Required when using `IsArchive` setting; defines the archive to be extracted before files are copied.
      * skipExisting: Will skip the file if it already exists
      * dontCreateTargetDir: Will not create destination directory; will fail if it doesn't exist.