Avantgarde exposes a single class and 2 methods.

**Updater** : Class
  * Arguments
    * string path: The application root path.
    * bool updateAG: Update the Avantgarde binary. default=false; Used to enable new features if needed.
  * Methods
    * CheckForUpdates()
      * Returns bool, true if an update is available. (If settings "CurrentVersion" is lower than the file manifests "TargetVersion"
    * Update()
      * void. Starts the update process.

