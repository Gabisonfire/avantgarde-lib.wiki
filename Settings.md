# Settings
The settings file need to be placed in the application folder. The Avantgarde updater will need this file to work.

* IsArchive: bool
  * Tells the updater that it will download and extract an archive before attempting to move files. Setting this to "true" will require one file to have a "master" tag. Refer to [file manifest].
* Relaunch: bool
  * Whether or not the updater should relaunch the application after the update.
* ExeName: string
  * The application exe name (without the .exe).
* CloseMethod: string = "wait", "kill", "waitAndKill"
  "CloseMethod": "wait",
  "TempDir": "temp/",
  "FileManifest": "http://localhost:8080/files.json",
  "CurrentVersion": "0.0.2.0"