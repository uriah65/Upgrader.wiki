## A Simple Deployment and Upgrade Utility for .Net applications.

We all know and love ClickOnce technology created by Microsoft to install and update .Net desktop applications. It is a great tool, but is often too much, too slow, too intrusive and too ceremonial to use. 

From the very beginning .Net desktop application where designed with ability to be installed by copying files, without a need for any registration or installation. If application upgrade is required, - a newer files can be copied. This is exactly the idea behind the Upgrader utility. 

The utility is set up to execute in place of the main .Net application. Upgrader compares dates of the application files in the local folder with the dates of the files in a deployment directory. If newer files are discovered they are copied over to the local folder. After compassion is finished, upgrader starts the main application.


## Upgrader setup

Here is how to set up an application (MyApp.exe) with the upgrader utility.

**Create application deployment directory**

1. Allocate a network directory and set up read-only permissions to the users. 
2. Copy applications files to the directory and include two upgrader files.
3. Modify Upgrader.exe.config file to point to the deployment directory and MyApp.exe file.

 ![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig01.png)

**Set up client's PC**

1. Copy two upgrader files to the client's application folder.
2. Drag out a shortcut for Upgrader.exe to the client's desktop and name it MyApp.
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig02.png)

**First run**

1. Click on the shortcut and execute Upgrader.exe.
2. Upgrader will discover 'new' application files in the deployment directory and copy them locally.
3. Upgrader will start MyApp.exe.
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig03.png)

**Regular Use**

1. Each time user clicks on the shortcut the upgrader will keep comparing local files with the files in the deployment directory.
2. As soon as newer files are discovered, upgrader will copy them over before start MyApp.exe. 
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig04.png)



## Upgrader Configuration Settings

Upgrader configuration is defined in **Upgrader.exe.config**. It includes:

* **DeploymentDirectory** - The path to the deployment directory where the master copy of the application files is stored. For example: _\\\\networkshare\myapplication\base_.
(required, string)

* **StartuApplicationExe**  - The name of the main application executable that has to be started when Upgrader finishes. Can include arguments for the main application. For example _MyApplication.exe arg1, arg2_.
(optional, string)

* **StartupApplication Name**  - Display name of the main application. This string is used for the title of the Upgrade Pop window and error notification windows.
(optional, string)

* **ShowUpgradePopup** - Allows to show an upgrade notification window that pops when the Upgrader copies a new version of the main application. (optional, boolean)

* **ManifestFile**  - The name of an optional text file located in the deployment directory to control advanced features of the Upgrader, such as list of the files to be upgraded, mandatory upgrade files and other. (optional, string).

## Some points of interest

Here are some interesting points

1. If MyApp.exe is running, upgrader will not be able to replace MyApp.exe file, because it is locked. An error message "Another version of the application is running" will be shown.
2. If newer Upgrader.exe file is placed in the deployment directory, it cannot be copied to the local folder, because local Upgrader.exe is running and locked. Because of this Upgrader.exe file name is excluded from the date comparasion. (Upgrade the upgrader issue.)
3. File Upgrader.exe.config can be changed in the deployment directory, and the newer version will be copied to the local folder. However, it will be effective only on the next run.
4. If local files are marked as read-only, file copy function will fail. Because of this upgrader removes read-only flag from all files in local directory.