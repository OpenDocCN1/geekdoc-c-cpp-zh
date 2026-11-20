# Creating and Executing Windows Applications

Just to show how easy it’s going to be, you can now create a working Windows application. I’ll defer discussion of the program until I’ve covered the necessary ground for you to understand it in detail. You will see, though, that the processes are straightforward.

# Creating an MFC Application

To start with, if an existing project is active — as indicated by the project name appearing in the title bar of the Visual C++ main window — you can select Close Solution from the File menu. Alternatively, you can create a new project and have the current solution closed automatically. Create directory for solution is selected by default in the New Project dialog.

To create the Windows program, select New  Project from the File menu or press Ctrl+Shift+N; then set the project type as MFC in the left pane, and select MFC Application as the project template. Enter the project name as Ex1_03. When you click OK, the MFC Application Wizard dialog is displayed. The dialog has options for the features you can include in your application. These are identified by the items in the list on the left of the dialog.

Click Application Type to display these options. Click the Tabbed documents option to deselect it and select Windows Native/Default from the drop-down list to the right. The dialog should then look as shown in Figure 1-10.

Click Advanced Features next, and deselect all the options except for the Printing and Print Preview and Common Control Manifest options so that the dialog looks as shown in Figure 1-11. Note how the small image at the top left of the dialog changes as you check or uncheck options.

![](bbox=[0.092, 0.562, 0.752, 0.932])

FIGURE 1-10