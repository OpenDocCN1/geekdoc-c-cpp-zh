```
private AddIn _addInInstance;

public void LinkUnLink()
{
    Windows windows = _applicationObject.Windows;

    //Grab references to the Solution Explorer
    and the Toolbox
    Window solExplorer =
        windows.Item(EnvDTE.Constants.vsWindowKind

    Window toolbox =
    windows.Item(EnvDTE.Constants.vsWindowKindToolbox);

    //Use the Windows2 collection to create a
    linked window/window
    //frame to hold the Toolbox and Solution
    Explorer windows
    Window windowFrame;
    windowFrame =
    windows.CreateLinkedWindowFrame(solExplorer,
    toolbar,
    vsLinkedWindowType.vsLinkedWindowTypeTabbed);

    //At this point, we have created a linked
    window with two tabbed
    //"interior" windows: the Solution Explorer,
    and the Toolbox...

    MessageBox.Show("Press OK to Unlink the
    windows", "LinkUnLink",
    MessageBoxButtons.OK,
    MessageBoxIcon.None);

    //To unlink the windows:
    // – Use the window frame's LinkedWindows
    collection
    // – Remove the window objects from this
    collection
    windowFrame.LinkedWindows.Remove(toolbox);
    windowFrame.LinkedWindows.Remove(solExplorer).
}
}
```

# Command Bars

A command bar is a menu bar or toolbar; from an object model perspective, these are represented by CommandBar objects. Because menu bars and toolbars are hosted within a window, you reference specific CommandBar objects via the Window object through the Window.CommandBars property. In turn, every CommandBar plays host to controls such as buttons and drop-downs. Figure 14.5 shows the Solution Explorer tool window with its command bar highlighted.