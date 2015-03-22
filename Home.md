## A Simple Deployment and Upgrade Utility for .Net applications.

We all know and love ClickOnce technology created by Microsoft to install and update .Net desktop applications. It is a great tool, but is often too much, too slow, too intrusive and too ceremonial to use. 

From the very beginning .Net desktop application where designed with ability to be installed as a file copy. If application upgrade is required, - a newer files can be copied. This is exactly the idea of the Upgrader utility. 

A small utility Upgrader.exe is executed before the main .Net application. The utility compares dates of the application files in the local folder with the file dates in a deployment application directory. If newer has newer dates have discovered, files get copied to the local folder before main application starts.


## Upgrader setup

A copy of application files is placed in a network directory called application base. Users should have read-only access to the directory, and even execute permissions from it, can be revoked. On a user's PC Upgrader.exe and Upgrader.exe.config has to be placed in application directory. 

**Create Application Base folder**

1. Allocate network directory, - application base with read-only permissions to the users.
2. Copy applications files in the base directory together with two upgrader files.
3. Modify configuration file to point to application base folder, MyApp.exe file and specify additional options if required.
 ![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig01.png)

**Set up client PC**

1. Copy two upgrader files to the client's application folder.
2. Drag out a shortcut for Upgrader.exe to the client's desktop and name it MyApp.
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig02.png)

**Deploy**

1. Execute Upgrader.exe first time.
2. Upgrader will discover 'new' application files in the base directory.
3. it will copy them to the local folder and will start MyApp.exe.
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig03.png)

**Regular Use**

1. Each time user clicks on the short-cut, Upgrader compares local file dates with files in the base directory. If no new files found, it start MyApp.exe.
2. As soon as newer versions of the files has been posted to the application base, ...
3. ... Upgrader copies them over before start MyApp.exe. 
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig04.png)




## Upgrader Configuration Settings

Configuration settings is defined in Upgrader.exe.config. They include the following:

* **SourceDirectory** - The path to the application code base, location where current version of the application files are stored. For example: _\\networkshare\myapplication\base_.
(required, string)

* **StartUpArguments**  - The name of the application executable file and optional arguments, that has to be started after Upgrader finishes. For example _MyApplication.exe arg1, arg2_.
(optional, string)

* **Application Name**  - Name of the application controlled by upgrader. This message is used as a title of the Upgrade Message pop-up window and error notification windows. If not setup, - default name 'Upgrader' will be used.
(optional, string)

* **ShowUpgradeMessage** - Allows to show or hide a message window with animation that pops up, when Upgrader founds a new version of the application. (optional, boolean)

* **ManifestFile**  - The name a text file that may be located in the code base directory to control advanced features of the Upgrader, such as list of the files to be upgraded, mandatory upgrade files and other. (optional, string).
