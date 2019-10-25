These are the steps Avantgarde does during the update.

1. When CheckForUpdates() is called, Avantgarde will gather the file manifest, compare the versions and check if the avantgarde updater binary is present in the application folder, if not, will download it. The method will return "true" if an update is available.
2. The file manifest is read and the files are downloaded
3. The calling app is terminated
4. The files are moved/copied to their destinations
5. The version string is updated in the settings file
6. The application is relaunched