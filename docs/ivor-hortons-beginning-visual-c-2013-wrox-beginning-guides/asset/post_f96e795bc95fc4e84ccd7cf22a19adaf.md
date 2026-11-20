
```cpp
{
    m_Scale = aDlg.m_Scale;        // Get the new scale
    ResetScrollSizes();            // Adjust scrolling to the new scale
    InvalidateRect( NULL );        // Invalidate the whole window
}
```

With the ResetScrollSizes() function, taking care of the scrollbars isn't complicated. Everything is covered by the one additional line of code.

Now you can build the project and run the application. You'll see that the scrollbars work just as they should. Note that each view maintains its own scale factor, independently of the other views.

That's all you need in order to scale the view. You can have multiple scrolled views, all at different scales, and what you draw in one view displays at the appropriate scales in the other views.

## WORKING WITH STATUS BARS

With each view now being scaled independently, there's a real need to have some indication of what the current scale in a view window is. A convenient way to do this would be to display the scale in the status bar for each view window. A status bar was created by default in the Sketcher main application window, but not in the view windows. Usually, a status bar appears at the bottom of a window, below the horizontal scrollbar, although you can arrange for it to be at the top of the client area. A status bar is divided into segments called panes; the status bar in the main application window in Sketcher has four panes. The one on the left contains the text “Ready,” and the other three are the areas on the right that are used as indicators when Caps Lock, Num Lock, and Scroll Lock are in effect.

It's possible for you to write to the status bar that the Application Wizard supplied by default, but you need access to the m_wndStatusBar member of the CMainFrame object for the application, as this represents it. It's a protected member of the class, so you must either add a public member function that you can call from outside of the class to modify the status bar, or add a member to return a reference to m_wndStatusBar.

You may well have several views of a sketch, each with its own view scale, so you really want each view window to display its own scale. A good approach would be to give each child window its own status bar. The m_wndStatusBar object in CMainFrame is an instance of the CStatusBar class. You can use the same class to implement your own status bars in the view windows.

### Adding a Status Bar to a Frame

The CStatusBar class defines a control bar with multiple panes in which you can display information. The first step to using CStatusBar is to add a data member for the status bar to the definition of CChildFrame, which is the frame window for a view. Add the following declaration to the public section of the class:

```
CStatusBar m_StatusBar;        // Status bar object
```

> NOTE A status bar should be part of the frame, not part of the view. You don't want to scroll a status bar or draw over it. It should just remain anchored to the bottom of the window. If you were to add a status bar to the view, it would appear inside the scrollbars and would be scrolled whenever you scrolled the view. Drawing over the part of the view containing the status bar would cause the bar to be redrawn, leading to an annoying flicker. Having the status bar as part of the frame avoids all these problems.

### Creating Status Bar Panes

To create panes in a status bar, you call the SetIndicators() function for the status bar object. This function requires two arguments, a const array of indicators of type UINT and the number of elements in the array. Each element in the array is a resource symbol that will be associated with a pane in the status bar, and each resource symbol must have an entry in the resource string table that will define the default text in the pane. The IDs for status panes start with ID_INDICATOR_, and there are standard resource symbols, such as ID_INDICATOR_CAPS and ID_INDICATOR_NUM, which are used to identify indicators for the Caps Lock and Num Lock keys, respectively. You can see these in use if you look at the implementation of the OnCreate() function in the CMainFrame class. The standard symbols appear in the MFC string table resource so you should take a look at that. Double-click the String Table resource in Resource View and double-click the String Table entry to display the table. The string table for Sketcher is shown in Figure 16-11 as a floating window.

![](img/a15a882028969bf2beb78a417e3d0eec_815_0.png)

FIGURE 16-11

Figure 16-11 shows string table entries for our menu items. Each entry consists of three parts: the ID, the value for the ID, which is a unique integer value, and the string. If you scroll the string table down, you will find the status pane entries for the application window; the first has the ID ID_INDICATOR_EXIT. Incidentally, clicking a column-heading in the string table pane will sort the entries in ascending order of that column.

You can create your own entries in the string table for indicator resource symbols. Right-click any entry in the string table and select New String from the menu. Alternatively, just press the Insert key. If you right-click the new entry and select Properties from the menu, you will be able to change its default ID to ID_INDICATOR_SCALE and the caption to View Scale : 1.

You should initialize the m_StatusBar member before the visible view window is displayed. Using the Properties window for the CChildFrame class, you can add a message handler to the class that will be called in response to the WM_CREATE message that is sent to the application when the window is to be created. Add the following code to the OnCreate() handler:

```
int CChildFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if(CMDIChildWnd::OnCreate(lpCreateStruct) == -1)
        return -1;

    // Create the status bar
    m_StatusBar.Create(this);
    static UINT indicators[] = { ID_SEPARATOR, ID_INDICATOR_SCALE };
    m_StatusBar.SetIndicators(indicators, _countof(indicators));

    return 0;
}
```

The generated code isn't bolded. There's a call to the base class version of OnCreate(), which takes care of creating the definition of the view window. It's important that you don't delete this function call; otherwise, the window is not created.

Calling the Create() function for the CStatusBar object creates the status bar. You pass the this pointer for the current CChildFrame object to the Create() function, setting up a connection between the status bar and the window that owns it. The indicators that define the panes in the status bar are typically defined as an array of UINT elements. Here you define indicators as an array that is initialized just with the ID for a separator and the symbol for your status pane. When you want to add more panes to a status bar, you can separate them by including ID_SEPARATOR symbols between your symbols in the indicators array. You call the SetIndicators() function for the status bar object with the address of indicators as the first argument and a count of the number of elements in the array as the second argument. Here, this creates a single pane to the right in the status bar.

When the first pane indicator is ID_SEPARATOR, the pane is automatically stretched to align subsequent panes to the right in the status bar. You can call SetPaneStyle() for a pane referenced by its index in the indicators array to set the pane style. The first argument to SetPaneStyle() is the pane index and the second a UINT value specifying the style or styles to be set. Only one pane can have the SBPS_STRETCH style, which stretches the pane to fill the available space in the status bar. Other styles you can set for a pane are as follows:

| SBPS_NORMAL | No stretch, borders, or pop-out styles set. |
| SBPS_POPUP | Border reversed, so text pops out. |
| SBPS_NOBORDERS | No 3D borders. |
| SBPS_DISABLED | No text drawn in the pane. |

You just OR the styles together when you want to set more than one style for a pane.

### Updating the Status Bar

If you build and run the code now, the status bars appear, but they show only a scale factor of one, no matter what scale factor is actually being used — not very useful. This is because there is no mechanism in place for updating the status bar. You need to add code somewhere to change the text in the status bar pane each time a different scale is chosen. The obvious place to do this is in the CSketchView class because that's where the current view scale is recorded.

You can update a pane in the status bar by adding an UPDATE_COMMAND_UI handler that is associated with the indicator symbol for the pane. Right-click CSketchView in Class View, and select Class Wizard from the pop-up. This will display the MFC Class Wizard dialog. As you can see, this enables you to create and edit a whole range of functions in a class and provides an alternative way to access any class member.

If it's not already visible, select the Commands tab in the dialog; this enables you to add command handlers to the class. Select ID_INDICATOR_SCALE in the Object IDs pane; this ID identifies the status bar pane you want to update. Then, select UPDATE_COMMAND_UI in the Messages pane. The dialog should look like Figure 16-12.

![](img/a15a882028969bf2beb78a417e3d0eec_817_0.png)
