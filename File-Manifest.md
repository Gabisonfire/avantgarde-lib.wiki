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
  * The version you want your application to be updated to. <major version>.<minor version>.<build number>.<revision> format
* files: array of files to update
  * source: string
    * The source of the file, can be a path or a url