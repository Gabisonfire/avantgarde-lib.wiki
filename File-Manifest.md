# File Manifest
The file manifest is where you define the files to be updated.

Example:
```json
{
    "TargetVersion": "0.0.2.0",
    "files": [
        {
            "source": "http://localhost:8080/dummy",
            "destination": "dummy"
        },
        {
            "source": "http://localhost:8080/test.zip",
            "destination": "C:\\test\\allo\\test.zip",
            "tags" : ["static"]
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
    * Where the file should be place on disk. View tags
  * tags: string array
    * Values available:
      * static: Defines the destination path as static ie full path. Otherwise relative to the application directory.
      * master: Required when using IsArchive, defines the archive to be extracted before files are copied.
      * skipExisting: Will skip the file if it already exists
      * dontCreateTargetDir: Will not create destination directory