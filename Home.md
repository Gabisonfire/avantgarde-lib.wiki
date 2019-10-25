# Avantgarde

* [File Manifest](https://github.com/Gabisonfire/avantgarde-lib/wiki/File-Manifest)
* [Settings](https://github.com/Gabisonfire/avantgarde-lib/wiki/Settings)
* [Class Reference](https://github.com/Gabisonfire/avantgarde-lib/wiki/Class-Reference)
* [Update flow](https://github.com/Gabisonfire/avantgarde-lib/wiki/Update-flow)

### Quickstart

```cs
using System;
using Avantgarde.Core;

namespace Test
{
    class Program
    {
        static void Main(string[] args)
        {
            Updater update = new Updater(AppDomain.CurrentDomain.BaseDirectory);
            if(update.CheckForUpdates())
            {
                update.Update();                
            }   
        }
    }
}
```

Create and put "ag_settings.json" file in the root of your application folder.

```json
{
  "IsArchive": false,
  "Relaunch": true,
  "ExeName": "myapp.exe",
  "CloseMethod": "wait",
  "TempDir": "temp/",
  "FileManifest": "http://myupdaterepo.com/files_to_update.json",
  "CurrentVersion": "1.3.2.0"
}
```