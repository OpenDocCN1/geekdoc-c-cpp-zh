

```
CTaskDialog(
    const CString& content,        // Content of the dialog
    const CString& maininstr,      // Main instruction in the dialog
    const CString& title,          // Title bar text
    int buttons = TDCBF_OK_BUTTON|TDCBF_CANCEL_BUTTON, // Buttons in the dialog
    int nOptions = TDF_ENABLE_HYPERLINKS|TDF_USE_COMMAND_LINKS, // Dialog options
    const CString& footer = _T("")    // Footer string in the dialog
);
```

Note that the default button values are different from those of the ShowDialog() function. Here the defaults are for OK and Cancel buttons rather than Yes and No buttons. Here's how you could use this constructor:

```
CTaskDialog scaleDlg(
    _T("Choose the View Scale"),
    _T("Click on the view scale you want:"),
    _T("View Scale Selector"));
```

When you use this constructor, you typically customize the object by calling member functions before displaying the dialog.

The more comprehensive constructor adds two parameters that specify the IDs for a range of command controls:

```
CTaskDialog(
    const CString& content,        // Content of the dialog
    const CString& maininstr,      // Main instruction in the dialog
    const CString& title,          // Title bar text
    int nIDCommandFirst,           // String ID of the first command
    int nIDCommandLast,            // String ID of the last command
    int buttons,                   // Buttons in the dialog
    int nOptions = TDF_ENABLE_HYPERLINKS|TDF_USE_COMMAND_LINKS, // Dialog options
    const CString& footer = _T("")    // Footer string in the dialog
);
```

As you see, there are no default button values in this case. This constructor produces an object that encapsulates a dialog that is similar to the one produced by the ShowDialog() function.

## Adding Radio Buttons

You can add radio buttons to a CTaskDialog object using the AddRadioButton() function. Here's how you could add radio buttons to the scaleDlg object that was created in the previous section:

```
const int SCALE_1(1001), SCALE_2(1002), SCALE_3(1003), SCALE_4(1004);
scaleDlg.AddRadioButton(SCALE_1, _T("View scale 1"));
scaleDlg.AddRadioButton(SCALE_2, _T("View scale 2"));
scaleDlg.AddRadioButton(SCALE_3, _T("View scale 3"));
scaleDlg.AddRadioButton(SCALE_4, _T("View scale 4"));
int result = scaleDlg.DoModal();
```

The first statement defines four integer constants that you use to identify the radio buttons. The AddRadioButton() function is called four times to add four radio buttons, each identified by the first argument, with the annotation for each radio button specified by the second argument. Executing this fragment, following the statement in the previous section that creates the scaleDlg, will display the dialog shown in Figure 18-12.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1129_0.png)

FIGURE 18-12

The first radio button is selected by default. If you wanted to have a different radio button selected by default, you could call the SetDefaultRadioButton() function for the dialog before you display it. For example:

```
scaleDlg.SetDefaultRadioButton(SCALE_3);
```

The argument to the function is the ID of the button you want to set as the default selection.

You can remove all the radio buttons from a CTaskDialog object by calling its RemoveAllRadioButtons() function. You would do this if you wanted to add a different set of radio buttons before you re-display the dialog.

## Getting Output from Radio Buttons

You can obtain the ID of the radio button that is selected when the dialog closes by calling the GetSelectedRadioButtonID() function for the dialog object. Here's how you can get output from scaleDlg:

```
if(scaleDlg.DoModal() == IDOK)
{
    switch(scaleDlg.GetSelectedRadioButtonID())
    {
    case SCALE_1:
        m_Scale = 1;
        break;
    case SCALE_2:
        m_Scale = 2;
        break;
    case SCALE_3:
        m_Scale = 3;
        break;
    case SCALE_4:
        m_Scale = 4;
        break;
    }
}
```

You display the dialog by calling DoModal() for scaleDlg. You want to check the state of the radio buttons in the dialog only when the OK button is used to close the dialog, and the if statement verifies that the return from DoModal() corresponds to the OK button. The GetSelectedRadioButtonID() function returns the ID of the radio button that is selected, so the switch statement sets the value of the m_Scale member, depending on the ID that is returned.

The CTaskDialog class is a convenient and more flexible alternative to the AfxMessageBox() function, especially when you want to get user input in addition to communicating a message. There are also many more functions that the CTaskDialog class defines for manipulating and updating the dialog that I have described here. However, creating a dialog resource using the toolbox provides you with a much wider range of controls that you can use and gives you complete flexibility in how the dialog is laid out. Further, when you use the CTaskDialog class in an application that you want to run with Windows XP or earlier operating systems, you must call the IsSupported() function to verify that the class is supported before you attempt to use it, and you will need to program for an alternative dialog creation process when it isn't. For these reasons, you will find that most dialogs are best created as a dialog resource or through AfxMessageBox().

## WORKING WITH STATUS BARS

With each view now being scaled independently, there's a real need to have some indication of what the current scale in a view is. A convenient way to do this would be to display the scale in the status bar for each view window. A status bar was created by default in the Sketcher main application window. Usually, the status bar appears at the bottom of an application window, below the horizontal scrollbar, although you can arrange for it to be at the top of the client area. The status bar is divided into segments called panes; the status bar in the main application window in Sketcher has four panes. The one on the left contains the text “Ready,” and the other three are the recessed areas on the right that are used as indicators to record when Caps Lock, Num Lock, and Scroll Lock are in effect.

It's possible for you to write to the status bar that the Application Wizard supplied by default, but you need access to the m_wndStatusBar member of the CMainFrame object for the application, as this represents it. As it's a protected member of the class, you must either add a public member function to modify the status bar from outside the class, or add a member to return a reference to m_wndStatusBar.

You may well have several views of the same sketch, each with its own view scale, so you really want to associate displaying the scale with each view. Our approach will be to give each child window its own status bar. The m_wndStatusBar object in CMainFrame is an instance of the CMFCStatusBar class. You can use the same class to implement your own status bars in the view windows.

### Adding a Status Bar to a Frame

The CMFCStatusBar class defines a control bar with multiple panes in which you can display information. We will be using this in a very simple way, but the CMFCStatusBar class provides a great deal of advanced capability, including the ability to display icons in status bar panes. Consult the Visual C++ 2010 documentation for the CMFCStatusBar class for more information on this.

The first step to using CMFCStatusBar is to add a data member for the status bar to the definition of CChildFrame, which is the frame window for a view. Add the following declaration to the public section of the class:

```
CMFCStatusBar m_StatusBar; // Status bar object
```

> NOTE Status bars should be part of the frame, not part of the view. You don't want to be able to scroll the status bars or draw over them. They should just remain anchored to the bottom of the window. If you added a status bar to the view, it would appear inside the scrollbars and would be scrolled whenever you scrolled the view. Drawing over the part of the view containing the status bar would cause the bar to be redrawn, leading to an annoying flicker. Having the status bar as part of the frame avoids these problems.

### Creating Status Bar Panes

To create the panes in the status bar, you call the SetIndicators() function for the status bar object. This function requires two arguments, a const array of indicators of type UINT and the number of elements in the array. Each element in the array is a resource symbol that will be associated with a pane in the status bar, and each resource symbol must have an entry in the resource string table that will be the default text in the pane. There are standard resource symbols, such as ID_INDICATOR_CAPS and ID_INDICATOR_NUM, which are used to identify indicators for the Caps Lock and Num Lock keys respectively, and you can see these in use if you look at the implementation of the OnCreate() function in the CMainFrame class. They also appear in the string table resource.

You can create your own indicator resource symbol by extending the String Table resource in Resource View: click the ▽ symbol, double-click the String Table entry to display the table, and then press the insert key. If you right-click the new entry in the table and select Properties from the menu, you will be able to change the ID to ID_INDICATOR_SCALE and the caption to View Scale : 1.

You should initialize the m_StatusBar data member just before the visible view window is displayed. So, using the Properties window for the CChildFrame class, you can add a function to the class that will be called in response to the WM_CREATE message that is sent to the application when the window is to be created. Add the following code to the OnCreate() handler:

```
int CChildFrame::OnCreate(LPCREATESTRUCT lpCreateStruct)
{
    if(CMDIChildWndEx::OnCreate(lpCreateStruct) == -1)
    return -1;

// Create the status bar
static UINT indicators[] = { ID_INDICATOR_SCALE };
m_StatusBar.Create(this);
m_StatusBar.SetIndicators(indicators, sizeof(indicators)/sizeof(UINT));
m_StatusBar.SetPaneStyle(0, SBPS_STRETCH); // Stretch the first pane
}
return 0;
```

The generated code isn't bolded. There's a call to the base class version of the OnCreate() function, which takes care of creating the definition of the view window. It's important not to delete this function call; otherwise, the window is not created.

