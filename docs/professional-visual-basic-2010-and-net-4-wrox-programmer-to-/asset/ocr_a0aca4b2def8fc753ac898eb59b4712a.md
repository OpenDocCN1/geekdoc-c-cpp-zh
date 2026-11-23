# # The File Types Editor

The File Types Editor can be used to create the required registry entries to establish a *file association* for the application being installed. A file association is simply a link between a particular file extension and a particular application. For example, the file extension `.docx` is normally associated with Microsoft WordPad or Microsoft Word.

When you create a file association, not only do you create a link between the file extension and the application, you also define a set of actions that can be performed from the context menu of the file with the associated extension. For example, when you right-click a document with an extension of `.docx`, you get a context menu that can contain any number of actions, such as Open and Print. The action in bold (Open, by default) is the default action to be called when you double-click the file, so in the example, double-clicking a Word document starts Microsoft Word and loads the selected document.

Let's walk through the creation of a file extension for the application. Suppose that the application uses a file extension of `.set` and that the file is to be opened in the application when it is double-clicked. Start the File Types Editor, which contains a single pane. In a new deployment project, this pane will only contain a root node called “File Types on Target Machine.”

To add a new file type, make sure the root element is selected in the editor. You can then choose Add File Type from the Action menu, or right-click on the root node and select Add File Type. Give the new file type the name “Example File Type.”

Next, you must set the extension and application for this file type. Use the Properties window (shown in Figure 34-8). Enter `.set` as the value for the Extensions property.

![](bbox=[0.15, 0.465, 0.78, 0.73])

FIGURE 34-8

To associate an application with this file type, use the Command property. The ellipses button for this property presents you with a dialog from which you can select an executable file contained within any of the folders defined in the File System Editor. In this case, you’ll select Primary Output from Windows Application (active) from the Application Folder as the value for Command.

When this new file type was first created, a default action was added for you called `Open` — select it. Now take a look at the Properties window again. Notice the Arguments property: You can use this to add command-line arguments to the application defined in the last step. In the case of the default action that has been added for you, the arguments are “\*1”, where the value “\*1” will be replaced by the filename that invoked the action. You can add your own hard-coded arguments (such as /d). You can set an action to be the default by right-clicking it and selecting Set as Default from the pop-up menu.