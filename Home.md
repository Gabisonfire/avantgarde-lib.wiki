# Avantgarde

### Quickstart

```cs
using System;
using Avantgarde.Core;

namespace Tests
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

ag_settings.json file in the application folder.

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