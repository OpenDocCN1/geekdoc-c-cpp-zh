```
Windows windows = _applicationObject.Windows;
Window window =
windows.Item(Constants.vsWindowKindSolutionExplorer);
```

# Interacting with Windows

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
| WindowState | The current state of the window (via a vsWindowState enum value: vsWindowStateMaximize, vsWindowState-Minimize, vsWindowStateNormal). |