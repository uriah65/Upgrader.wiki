Welcome to the Upgrader wiki!
(Draft)

## Configuration Settings

Configuration settings is defined in Upgrader.exe.config. They include the following:

``
            &lt;setting name="SourceDirectory" serializeAs="String"&gt;
``
                <value>C:\Temp\Upgrader_base_files\</value>
            </setting>
            <setting name="ManifestFile" serializeAs="String">
                <value />
            </setting>
            <setting name="StartupArguments" serializeAs="String">
                <value />
            </setting>
            <setting name="ShowUpgradeMessage" serializeAs="String">
                <value>True</value>
            </setting>
            <setting name="ApplicationName" serializeAs="String">
                <value>Upgrader</value>
            </setting>

``
* **SourceDirectory** - (required) location where application deployment files are kept.

* **StartUpArguments**  - application exe file  followed by arguments
