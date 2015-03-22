## Stop File

If the file with the name _Stop.txt is present in the deployment directory, the Upgrader will perfrom an upgrade, but will not start main application. The window will pop up showing a text message from _Stop.txt file. If the file is empty, the default text **"Access to the application '...' is temporarily suspended."** will be shown.

## Manifest file

A text file with the name defined in Upgrader.exe.config can be placed in the deployment directory. Each line of this file should contain a file name that would be considered by the Upgrader. 
For example file can be named MyApp.manifest and can contain three lines


MyApp.exe

MyApp.dll

MyApp.txt

In this case only these three files will be considered by the Upgrader, but not the all files from the deployment folder.

In addition, text **_##overwrite_** can be put on a separate line of the manifest file. This will command the Upgrader to copy files listed in manifest from the deployment folder to the local application folder disregarding file dates.

## Some other points of interest

1. If MyApp.exe is running, upgrader will not be able to replace MyApp.exe file, because it is locked. An error message "Another version of the application is running" will be shown.
2. If newer Upgrader.exe file is placed in the deployment directory, it cannot be copied to the local folder, because local Upgrader.exe is running and locked. Because of this Upgrader.exe file name is excluded from the date comparasion. (Upgrade the upgrader issue.)
3. File Upgrader.exe.config can be changed in the deployment directory, and the newer version will be copied to the local folder. However, it will be effective only on the next run.
4. If local files are marked as read-only, file copy function will fail. Because of this Upgrader removes read-only flag from all files in local directory.
5. Upgrader is not making copy of any folders found in the deployment directory.