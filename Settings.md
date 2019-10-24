# Settings
The settings file need to be placed in the application folder. The Avantgarde updater will need this file to work.

* IsArchive: bool
  * Tells the updater that it will download and extract an archive before attempting to move files. Setting this to "true" will require one file to have a "master" tag. Refer to the [file manifest section](https://github.com/Gabisonfire/avantgarde-lib/wiki/File-Manifest)
* Relaunch: bool
  * Whether or not the updater should relaunch the application after the update.
* ExeName: string
  * The application exe name (without the .exe).
* CloseMethod: string = "none", "close", "kill", "waitAndKill"
  * How the application should be terminated.
    * none: Application will not terminate.
    * close: Application will be sent a CloseMainWindow() signal.
    * kill: Application process will be killed immediately.
    * waitAndKill: Application will be sent a CloseMainWindow() signal, will wait 5 seconds and then kill the process.
* TempDir: string
  * The temporary directory to use for file downloads. Relative to the Avantgarde binary folder.
* FileManifest: string
  * The URL (or path) to get the file manifest from. Refer to the [file manifest section](https://github.com/Gabisonfire/avantgarde-lib/wiki/File-Manifest) for more information.
* CurrentVersion: string
  * The current version of the application at the time of release using the <major version>.<minor version>.<build number>.<revision> format. This will be updated automatically.