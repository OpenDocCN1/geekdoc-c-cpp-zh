# TABLE 34-4: Custom Action Event Nodes

| EVENT | DESCRIPTION |
|---|---|
| Install | The actions defined for this event will be run when the installation of the files has finished, but before the installation has been committed. |
| Commit | The actions defined for this event will be run when the installation has been committed and have therefore been successful. |
| Rollback | The actions defined for this event will be run when the installation fails or is cancelled and rolls back the machine to the state it was in before the install was started. |
| Uninstall | The actions defined for this event will be run when the application is being uninstalled from the machine. |

Suppose that you want to start your application as soon as the installation is completed successfully. Use the following process to accomplish this.

First, decide when the action must occur. Using the preceding table, you can see that the Commit event will be run when the installation has been successful. Ensure that this node is selected in the editor. You are now ready to add the actual action you want to occur when the Commit event is called. Using the Action menu again, select Add Custom Action, which will display a dialog that you can use to navigate to your file (.dll, .exe, .com, or Windows script) that will be deployed in the file system output. For this example, navigate into the Application Folder by double-clicking it and then select Primary output from SampleForDeployment (Active), which is contained within the Application Folder.

As with most items in the editors, the new custom action has a number of properties. Table 34-5 describes some of the properties you are most likely to need.

# TABLE 34-5: Typical Custom Action Properties

| PROPERTY | DESCRIPTION |
|---|---|
| (Name) | This is the name given to the selected custom action. |
| Arguments | This property enables you to pass command-line arguments into the executable that makes up the custom action. This only applies to custom actions that are implemented in executable files (.exe). By default, the first argument passed in indicates what event caused the action to run. It can have the following values: /Install, /Commit, /Rollback, /Uninstall. |
| Condition | This enables you to enter a condition that will be evaluated before the custom action is run. If the condition evaluates to True, then the custom action will run; if the condition evaluates to False, then the custom action will not run. |
| CustomActionData | This property enables you to pass additional information to the custom action. |
| InstallerClass | If the custom action is implemented by an Installer class in the selected component, then this property must be set to True. If not, it must be set to False (consult the MSDN documentation for more information on the Installer class, which is used to create special installers for such .NET applications as Windows Services). The Installer class is located in the System.Configuration.Install namespace. |

Set the InstallClass property to equal False because your application does not contain an Installer class.

That's it. When you run the Windows Installer package and the installation is successful, the application will automatically start. The custom action that you implemented earlier is very simple, but custom actions can be used to accomplish any customized installation actions that you could want. Take some time to play around with what can be accomplished using custom actions. For instance, try creating a custom action that writes a short file into the Application directory.