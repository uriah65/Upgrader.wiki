## A Simple Deployment and Upgrade Utility for .Net applications.

We all know and love MS ClickOnce technology to install and update .Net desktop applications. It is a great tool, bu sometimes it is too much, too slow and too ceremonial to use.

As a rule, .Net desktop application do not require complicated installation and can be installed and updated by a simple file copy.

This is exactly the idea of the utility that is described here. I have been happily using it for a number of year in corporate environment and decided to share it here.

## Upgrader setup

A copy of application files is placed in a network directory called application base. Users should have read-only access to the directory, and even execute permissions from it, can be revoked. On a user's PC Upgrader.exe, Upgrader.Lib.dll and Upgrader.exe.config has to be placed in application directory. 

Upgrader.exe.config file configured to contain the name application exe file, path to the application base and optionally some other parameters. The following diagram explains what happens when user starts application from the desktop shortcut.

 
![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig01.png)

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


