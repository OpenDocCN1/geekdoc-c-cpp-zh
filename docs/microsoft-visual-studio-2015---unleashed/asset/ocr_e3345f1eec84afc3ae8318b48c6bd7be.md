| Category | Property | Description |
|---|---|---|
| Commands | Commands | Returns a collection of `Command` objects; in general, a command is an action that can be carried out within the IDE, such as opening or saving a file. |
| Debugger | Debugger | Returns the `Debugger` object. |
| Documents | ActiveDocument | Returns a `Document` object representing the currently active document. |
| Documents | Documents | Returns a collection of `Document` objects representing all open documents. |
| Event Notification | Events | Returns the `Events` object for handling event notifications. |
| Solutions and Projects | ActiveSolutionProjects | Returns a collection of the `Project` objects representing the projects that are currently selected within the Solution Explorer. |
| Solutions and Projects | Solution | Returns the `Solution` object for the currently loaded solution. |
| Windows and Command Bars | ActiveWindow | Returns a `Window` object representing the window within the IDE that currently has focus. |
| Windows and Command Bars | CommandBars | Returns a collection of `CommandBar` objects representing all the toolbars and menu bars. |
| Windows and Command Bars | MainWindow | Returns a `Window` object representing the IDE window itself. |
| Windows and Command Bars | StatusBar | Returns a `StatusBar` object representing Visual Studio's status bar. |
| Windows and Command Bars | ToolWindows | Returns a `ToolWindows` instance, which in turns provides access to a few of the most prominent tool windows: the Command window, Error List, Output window, Solution Explorer, Task List, and Toolbox. |
| Windows and Command Bars | WindowConfigurations | Returns a collection of `WindowConfiguration` objects; these objects represent the various window layouts in use by Visual Studio. |
| Category | Method | Description |
| Commands | ExecuteCommand | Executes an environment command. |
| — | LaunchWizard | Starts the identified wizard with the given parameters. |
| — | Quit | Closes Visual Studio. |

TABLE 14.2 DTE2 Properties and Methods for IDE Access

In summary, the DTE object is a tool for directly interacting with certain IDE components and providing access to the deeper layers of the API with its property collections. If you move one level down in the API, you find the major objects that form the keystone for automation.

# Solution and Project Objects

The `Solution` object represents the currently loaded solution. The individual projects within the solution are available via `Project` objects returned within the `Solution.Projects` collection. Items within a project are accessed in a similar fashion through the `Project.ProjectItems` collection.