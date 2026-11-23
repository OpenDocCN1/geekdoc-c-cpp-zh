You can set many options with the Publish page, but Table 34-6 describes some of the most important ones.

# TABLE 34-6: Important Publish Page Options

| PROPERTY/OPTION | DESCRIPTION | WHERE TO SET IT ON THE PAGE |
| :--- | :--- | :--- |
| Publishing Location | Specifies the virtual directory, network directory, or local directory to which the application will be published by ClickOnce | Text box labeled Publishing Folder Location. (Note that this can also be set in the first screen of the Publish Wizard.) |
| Installation URL | Specifies the location from which your application will be deployed by users. By default, this is the same as the Publishing Location, but it may be set to be elsewhere. | Text box labeled Installation Folder URL |
| Install Mode | Selects the online only vs. offline mode for the application | Option buttons under Install Mode and Settings. (Note that this can also be set in the second screen of the Publish Wizard.) |
| Publish Version | Sets the version of the application for publishing purposes. ClickOnce requires version changes to properly auto-update the application. | The text boxes under Publish Version. If the check box under those boxes is checked, the incremented version will be automatically incremented each time the application is published. |
| Prerequisites | Specifies the software that must be installed before your application can itself be installed, including elements such as the .NET Framework | The Prerequisites button brings up a dialog that enables standard prerequisites to be checked. The .NET Framework is checked by default. This dialog also enables you to specify the location for downloading prerequisites. See the next section, “The Bootstrapper,” for more information on prerequisites. |
| Miscellaneous options | Options for various purposes, such as the product name | The Options button brings up a dialog in which these options can be set. |
| Update options | Options that control the update process, including when the application updates (before or after it starts), the minimum version number required, etc. | These options are available only for applications that can run offline. The Updates button brings up a dialog controlling these options. |

# The Bootstrapper

Because applications deployed by ClickOnce are a part of the .NET Framework, the .NET Framework must be available on the user’s machine before your application can be installed and run. In addition, your application may require other items, such as a database or COM component, to be installed.

To provide for such needs, ClickOnce includes a bootstrapper that runs as the first step in the ClickOnce process. The bootstrapper is not a .NET program, so it can run on systems that do not yet have the .NET Framework installed. The bootstrapper is contained in a program called Setup.exe, which is included by ClickOnce as part of the publishing process.

When setup.exe runs, it checks for the prerequisites needed by the application, as specified in the Prerequisites options discussed previously. If needed, these options are then downloaded and installed. Only if the user’s system contains installed prerequisites does ClickOnce attempt to install and run your Windows application.

The MSDN documentation includes more details on configuring and using the ClickOnce bootstrapper.