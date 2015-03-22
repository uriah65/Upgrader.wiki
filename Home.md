## A Simple Deployment and Upgrade Utility for .Net applications.

We all know and love ClickOnce technology created by Microsoft to install and update .Net desktop applications. It is a great tool, but is often too much, too slow, too intrusive and too ceremonial to use. 

From the very beginning .Net desktop application where designed with ability to be installed by copying files, without a need for any registration. If application upgrade is required, - a newer files can be copied. This is exactly the idea of the Upgrader utility. 

The utility is executed in place of the main .Net application. The utility compares dates of the application files in the local folder with the file dates in a deployment directory. If files with a newer dates are discovered they  are copied over to the local folder. After compassion, the main application starts.


## Upgrader setup

Here are the step that can be performed to set up an application (MyApp.exe) with the upgrader utility.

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
2. Upgrader will discover 'new' application files in the deployment directory and will copy them locally.
3. Upgrader will start MyApp.exe.
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig03.png)

**Regular Use**

1. Each time user clicks on the shortcut the upgrader will compare local file dates with files in the deployment directory. If no new files are found, upgrader will start MyApp.exe.
2. As soon as newer files are discovered, upgrader will copy them over before start MyApp.exe. 
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig04.png)



## Upgrader Configuration Settings

Configuration settings is defined in **Upgrader.exe.config**. They include the following:

* **SourceDirectory** - The path to the application code base, location where current version of the application files are stored. For example: _\\networkshare\myapplication\base_.
(required, string)

* **StartUpArguments**  - The name of the application executable file and optional arguments, that has to be started after Upgrader finishes. For example _MyApplication.exe arg1, arg2_.
(optional, string)

* **Application Name**  - Name of the application controlled by upgrader. This message is used as a title of the Upgrade Message pop-up window and error notification windows. If not setup, - default name 'Upgrader' will be used.
(optional, string)

* **ShowUpgradeMessage** - Allows to show or hide a message window with animation that pops up, when Upgrader founds a new version of the application. (optional, boolean)

* **ManifestFile**  - The name a text file that may be located in the code base directory to control advanced features of the Upgrader, such as list of the files to be upgraded, mandatory upgrade files and other. (optional, string).
