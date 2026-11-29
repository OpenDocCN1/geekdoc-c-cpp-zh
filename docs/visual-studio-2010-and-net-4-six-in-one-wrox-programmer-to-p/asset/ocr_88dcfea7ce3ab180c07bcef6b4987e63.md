The Exec method is called by the IDE when a command is about to execute and whether QueryStatus previously stated that the add-in supports that command.

In the previous implementation, QueryStatus responds to the event only when the IDE is asking for the command status (and not for command text information). It checks if the only command known by the add-in is called, and, in this case, returns a status saying, “I’m supporting the command, so you can execute it when the user clicks on the menu item, and also it is enabled on the UI.”

Exec checks again if only the supported command is to execute. Then it shows the message box and signals that the command has been handled. The handle flag is important. Visual Studio can send the command to one or more add-ins (all that support the command). If one command does not set the handle flag (it can leave false intentionally), the next add-in also has the chance to handle it.

# Managing and Loading Add-Ins

The Add-In Wizard generated two configuration files with the .AddIn extension and puts them in the project. One of them, MySimpleAddIn.AddIn, is put into the same directory as the Connect.cs file. The other one is put into your user profile under the Documents\Visual Studio 10\Addins folder. This configuration file is used by Visual Studio 2010 to obtain information about your add-in, and create the required information in the registry to load the related COM component.

Starting the add-in results in launching a second instance of Visual Studio with the add-in installed. Figure 6-23 shows the Debug properties of the project that cause this second instance to launch:

![](bbox=[0.15, 0.51, 0.75, 0.91])

FIGURE 6-23: Debug properties of the add-in