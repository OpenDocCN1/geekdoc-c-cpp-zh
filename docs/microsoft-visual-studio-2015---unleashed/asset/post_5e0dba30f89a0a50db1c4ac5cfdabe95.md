
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_644_0.png)

### FIGURE 14.2 A simple code model object hierarchy.

To get an idea of the complete depth of the code model tree that can be accessed through the `CodeElements` collection, consult Table 14.5; this table shows all the possible `vsCMElement` values, the type they are used to represent, and a brief description of the type.

| Enumeration Value | Type | Description |
| :--- | :--- | :--- |
| vsCMElementAssignmentStmt | | An assignment statement |
| vsCMElementAttribute | | An attribute |
| vsCMElementClass | CodeClass | A class |
| vsCMElementDeclareDecl | | A declaration |
| vsCMElementDefineStmt | | A define statement |
| vsCMElementDelegate | CodeDelegate | A delegate |
| vsCMElementEnum | CodeEnum | An enumeration |
| vsCMElementEvent | CodeEvent | An event |
| vsCMElementEventDeclaration | | An event declaration |
| vsCMElementFunction | CodeFunction | A function |
| vsCMElementFunctionInvokeStmt | | A statement invoking a function |
| vsCMElementIDLCoClass | | An IDL co-class |
| vsCMElementIDLImport | | An IDL import statement |
| vsCMElementIDLImportLib | | An IDL import library |
| vsCMElementIDLLibrary | | An IDL library |
| vsCMElementImplementsStmt | | An implements statement |
| vsCMElementImportStmt | CodeImport | An import statement |
| vsCMElementIncludeStmt | | An include statement |
| vsCMElementInheritsStmt | | An inherits statement |
| vsCMElementInterface | CodeInterface | An interface |
| vsCMElementLocalDeclStmt | | A local declaration statement |
| vsCMElementMacro | | A macro |
| vsCMElementMap | | A map |
| vsCMElementMapEntry | | A map entry |
| vsCMElementModule | | A module |
| vsCMElementNamespace | CodeNamespace | A namespace |
| vsCMElementOptionStmt | | An option statement |
| vsCMElementOther | CodeElement | A code element not otherwise identified in this enum |
| vsCMElementParameter | CodeParameter | A parameter |
| vsCMElementProperty | CodeProperty | A property |
| vsCMElementPropertySetStmt | | A property set statement |
| vsCMElementStruct | CodeStruct | A structure |
| vsCMElementTypeDef | | A type definition |
| vsCMElementUDTDecl | | A user-defined type |
| vsCMElementUnion | | A union |
| vsCMElementUsingStmt | CodeImport | A using statement |
| vsCMElementVariable | | A variable |
| vsCMElementVBAttributeGroup | | A Visual Basic attribute group |
| vsCMElementVBAttributesStmt | | A Visual Basic attribute statement |
| vsCMElementVCBase | | A Visual C++ base |

## Working with Windows

The visible content portion of Visual Studio is represented by `Window` objects, which are instances of open windows within the IDE, such as the Solution Explorer, the Task List window, an open Code Editor window, and so on. Even the IDE itself is represented by a `Window` object.

Any given window is either a document window or a tool window. Document windows host documents that are editable by the Text Editor. Tool windows contain controls that display information relevant to the current context of the IDE; the Solution Explorer and Task List windows are examples of tool windows, and a VB source code file open in an editor is an example of a document window.

## Referencing Windows

If you need to retrieve an instance of a specific window, you have a few different options, each optimal for a given situation. For starters, the main IDE window is always available directly from the DTE object.

Click here to view code image

```
Window IDE = _applicationObject.MainWindow;
```

Obviously, if you need to perform a specific action against the IDE window, this is your quickest route.

The `DTE.ActiveWindow` property also provides direct and quick access to a `Window` object, in this case the currently active window.

Click here to view code image

```
Window currentWindow = _applicationObject.ActiveWindow;
```

The tool windows within the IDE (that is, the Command window, the Error List window, the Output window, the Solution Explorer, the Task List window, and the Toolbox) also have a direct way to retrieve their object model instances: you use the `DTE.ToolWindows` property. This property returns a `ToolWindows` object that exposes a separate property for each of the tool windows.

This code grabs a reference to the Task List window and closes it.

Click here to view code image

```
Window taskwin = _applicationObject.ToolWindows.TaskList;
taskwin.Close();
```

Finally, the fourth way to access an IDE window is through the `DTE.Windows` collection; this collection holds an entry for each IDE window. You can access a window from the collection either by using an integer representing the window's position within the collection or by providing an object or a string that represents the window you are trying to retrieve.

The following code grabs a handle to the Solution Explorer window.

Click here to view code image

```
Windows windows = _applicationObject.Windows;
Window window =
windows.Item(Constants.vsWindowKindSolutionExplorer);
```

## Interacting with Windows

Table 14.6 itemizes the properties and methods available on each Window object.

| Property | Description |
| :--- | :--- |
| AutoHides | A Boolean flag indicating whether the window can be hidden (applies only to tool windows). |
| Caption | The title/caption of the window. |
| Collection | The windows collection that the current window object belongs to. |
| CommandBars | A CommandBars collection of the command bars implemented by the window. |
| ContextAttributes | A collection of ContextAttribute objects; they are used to associate the current context of the window with the Dynamic Help window. |
| Document | If the Window object is hosting a document, this returns a reference to the document. |
| DTE | A reference to the root DTE object. |
| Height | The height of the window in pixels. |
| IsFloating | A Boolean flag indicating whether the window is floating or docked. |
| Left | The distance, in pixels, between the window's left edge and its container's left edge. |
| Linkable | A Boolean flag indicating whether the window can be docked with other windows. |
| LinkedWindowFrame | Returns a reference to the Window object that is acting as the frame for a docked window. |
| LinkedWindows | A collection of Window objects representing the windows that are linked within the same frame. |
| Object | Returns an object proxy that represents the window and can be referenced by name. |
| ObjectKind | A GUID indicating the type of the object returned from Window.Object. |
| Project | A Project instance representing the project containing the Window object. |
| ProjectItem | A ProjectItem instance representing the project item containing the Window object. |
| Selection | An object representing the currently selected item in the window. (For document windows, this might be text; for tool windows, this might be an item in a list; and so on.) |
| Top | The distance, in pixels, between the window's top edge and its parent's top edge. |
| Visible | A Boolean flag indicating whether the window is visible or hidden. |
| Width | The width of the window in pixels. |
| WindowState | The current state of the window (via a vsWindowState enum value: vsWindowStateMaximize, vsWindowStateMinimize, vsWindowStateNormal). |

| Method | Description |
|---|---|
| Activate | Gives the window focus. |
| Close | Closes the window; you can indicate, with a vsSaveChanges enum value, whether the window’s hosted document should be saved or not saved or whether the IDE should prompt the user to make that decision. |
| SetSelectionContainer | Passes an array of objects to the Properties window when the window object has focus. This property is mainly used for custom tool windows where you need to control what is displayed in the Properties window. |
| SetTabPicture | Specifies an object to use as a tab image; this image is displayed whenever the window is part of a tab group within the IDE. |

### TABLE 14.6 Window Object Members

Beyond the basics (such as using the Height and Width properties to query or affect a window’s dimensions or setting focus to the window with the SetFocus method), a few properties deserve special mention:

- The Document property gives you a way to programmatically interact with the document that the window is hosting (if any).
- The Project and ProjectItem properties serve to bridge the Window portion of the API with the Project/Solution portion; in a similar vein to the Document property, you can use these properties to interact with the project that is related to the window or the project item (such as the Visual Basic code file, text file, or resource file).
- If you are dealing with a tool window, the SetTabPicture method provides a way to set the tab icon that is displayed when the tool window is part of a group of tabbed windows. (For instance, the Toolbox window displays a wrench and hammer picture on its tab when part of a tabbed group.)
- Again, specifically for tool windows only, the SetSelectionContainer can be used to supply one or more objects for display within the Properties window. This capability is useful if you have a custom window where you need to control what is displayed in the Properties window when the window has focus. (All the standard VS windows already do this for you.)

Listing 14.2 contains an excerpt from a C# package; the method QueryWindows illustrates the use of the Window object. In this example, each window is queried to determine its type, and then a summary of each window is output in a simple message box.

### LISTING 14.2 A C# Routine for Querying the Windows Collection

Click here to view code image

```
using System;
using Extensibility;
using EnvDTE;
using EnvDTE80;
using Microsoft.VisualStudio.CommandBars;
using System.Resources;
using System.Reflection;
```
