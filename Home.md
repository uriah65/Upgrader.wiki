# [D R A F T ] Welcome to the Upgrader wiki!


![](https://github.com/uriah65/Upgrader/blob/master/Documents/Fig01.png)

## Configuration Settings

Configuration settings is defined in Upgrader.exe.config. They include the following:

* **SourceDirectory** - The path to the application code base, location where current version of the application files are stored. For example: _\\networkshare\myapplication\base_.
(required, string)

* **StartUpArguments**  - The name of the application executable file and optional arguments, that has to be started after Upgrader finishes. For example _MyApplication.exe arg1, arg2_.
(optional, string)

* **Application Name**  - Name of the application controlled by upgrader. This message is used as a title of the Upgrade Message pop-up window and error notification windows. If not setup, - default name 'Upgrader' will be used.
(optional, string)

* **ShowUpgradeMessage** - Allows to show or hide a message window with animation that pops up, when Upgrader founds a new version of the application. (optional, boolean)

* **ManifestFile**  - The name a text file that may be located in the code base directory to control advanced features of the Upgrader, such as list of the files to be upgraded, mandatory upgrade files and other. (optional, string).


