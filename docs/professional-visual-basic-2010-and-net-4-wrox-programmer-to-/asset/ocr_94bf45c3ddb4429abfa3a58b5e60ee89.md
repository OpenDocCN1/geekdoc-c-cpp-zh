# The Start Stage

The Start stage is the first stage of the installation. It contains the dialogs that need to be displayed to the user before the actual installation of the files begins. The Start stage should be used to gather any information from the user that may affect what is installed and where it is installed.

This stage is commonly used to ask the user to select the base installation folder for the application and which parts of the system should be installed. Another common task at this stage is asking users for their name and organization. At the end of this stage, the Windows Installer service determines how much disk space is required on the target machine and checks whether this amount of space is available. If the space is not available, then the user receives an error and the installation will not continue.

# The Progress Stage

The Progress stage is the second stage of the installer. This is where the actual installation of the files occurs. There isn't usually any user interaction during this stage, and typically one dialog indicates the current progress of the install, which is calculated automatically.

# The End Stage

Once the actual installation of the files has finished, the installer moves into the End stage. The most common use of this stage is to inform the user that the installation has been completed successfully. It is also often used to provide the option to run the application immediately or to view any release notes.

# Customizing the Order of Dialogs

The order in which the dialogs appear within the tree view determines the order in which they are presented to the user during an installation. Dialogs cannot be moved between different stages at runtime.

The order of the dialogs can be changed by dragging the respective dialogs to the position in which you want them to appear. You can also move a particular dialog up or down in the order by right-clicking it and selecting either Move Up or Move Down.

# Adding Dialogs

A set of predefined dialogs has been added to the project for you, enabling actions such as prompting a user for a registration code. If these do not match your requirements, you can add or remove dialogs in any of the stages.

When adding a dialog, you have the choice of using a built-in dialog or importing one. To illustrate how to add a dialog, consider an example of adding a dialog to display a ReadMe file to the user of a Windows Installer package. The ReadMe file needs to be displayed before the actual installation of the files occurs.

The first step to choose the mode in which the dialog is to be shown: Install or Administrative Install. In this example, you will use the Install mode. Next, you need to determine the stage at which the dialog is shown. In the example, you want to display the ReadMe file to the user before the actual installation of the files occurs, which means you have to show the ReadMe file in the Start stage. Make sure the Start node is selected below the Install parent node.

You are now ready to add the dialog. Using the Action menu again, select the Add Dialog menu item, which will display the dialog shown in Figure 34-10, from which you can choose the desired dialog.

![](bbox=[0.54, 0.665, 0.93, 0.9])

FIGURE 34-10