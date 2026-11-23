
foreach (Tools.CustomTaskPane pane in timerDisplayPanes)
{
    if (pane.Window == null)
    {
        docPane = pane;
        break;
    }
}

If a task window is found, then it is removed by calling the CustomTaskPanes.Remove() method. It is also removed from the local collection of task pane references.

```
// Remove document task pane
// (docPane == null)
{
    this.CustomTaskPanes.Remove(docPane);
    timerDisplayPanes.Remove(docPane);
}
```

The last event handler in this class is eventInterface_WindowActivate(), called when a window is activated. This method gets the timer for the active document (testing first to see if there is one, as new documents may not have had one added at the time this method is called) and sets the check box on the ribbon menu so that the check box is kept updated for the document:

```
private void eventInterface_WindowActivate(Word.Document Doc,
    Word.Window Wn)
{
    if (documentEditTimes.ContainsKey(This.Application.ActiveDocument.Name))
    {
        // Ensure pause check box in ribbon is accurate by getting start time
        documentTimer =
        documentEditTimes[This.Application.ActiveDocument.Name];
        // Set check box
        Globals.Ribbons.TimerRibbon.SetPauseStatus(documentTimer.IsActive);
    }
}
```

The code for ThisAddIn also includes two utility methods. The first of these, ToggleTaskPaneDisplay(), is used to show or hide the display of the task pane for the currently active document by setting the CustomTaskPane.Visible property.

```
internal void ToggleTaskPaneDisplay()
{
    // Ensure window has task window
    AddTaskPaneToWindow(This.Application.ActiveDocument.ActiveWindow);
    // toggle document task pane
    Tools.CustomTaskPane docPane = null;
    foreach (Tools.CustomTaskPane pane in timerDisplayPanes)
    {
        if (pane.Window == This.Application.ActiveDocument.ActiveWindow)
        {
            docPane = pane;
            break;
        }
    }
    docPane.Visible = !docPane.Visible;
}
```

The ToggleTaskPaneDisplay() method shown in the preceding code is called by event handlers on the ribbon control, as you will see shortly.

Finally, the class has another method that is called from the ribbon menu, which enables ribbon controls to pause or resume the timer for a document:

```
internal void PauseOrResumeTimer(bool pause)
{
    // Get timer
    DocumentTimer documentTimer =
        documentEditTimes[this.Application.ActiveDocument.Name];
    if (pause && documentTimer.IsActive)
    {
        // Freeze timer
        documentTimer.EditTime += DateTime.Now - documentTimer.LastActive;
        documentTimer.IsActive = false;
    }
    else if (!pause && documentTimer.IsActive)
    {
        // Resume timer
        documentTimer.IsActive = true;
        documentTimer.LastActive = DateTime.Now;
    }
}
```

The only other code in this class definition is an empty event handler for Shutdown, and the VSTO-generated code to hook up the Startup and Shutdown event handlers.

Next, the ribbon in the project, TimerRibbon, is laid out, as shown in Figure 49-13.

This ribbon contains a RibbonButton, a RibbonSeparator, a RibbonCheckBox, and a DialogBoxLauncher. The button uses the large display style, and has an OfficeImageId of StartAfter Previous, which displays the clock face shown in Figure 49-13. (These images are not visible at design time.) The ribbon uses the TabHome tab type, which causes its contents to be appended to the Home tab.

The ribbon has three event handlers, each of which calls on one of the utility methods in ThisAddIn described earlier:

```
private void group1_DialogLauncherClick(object sender,
    RibbonControlEventArgs e)
{
    // Show or hide task pane
    Globals.ThisAddIn.ToggleTaskPaneDisplay();
}
```

```
private void pauseCheckBox_Click(object sender, RibbonControlEventArgs e)
{
    // Pause timer
    Globals.ThisAddIn.PauseOrResumeTimer(pauseCheckBox.Checked);
}
```

```
private void toggleInPlayingButton_Click(object sender,
    RibbonControlEventArgs e)
{
    // Show or hide task pane
    Globals.ThisAddIn.ToggleTaskPaneDisplay();
}
```

![](img/70ec1e507fa16a933b9a183760a019c9_1609_0.png)

### FIGURE 49-13

The ribbon also includes its own utility method, SetPauseStatus(), which as you saw earlier is called by internal void SetPauseStatus(bool isPaused)

```
internal void SetPauseStatus(bool isPaused)
{
    // Ensure checkbox is accurate
    pauseCheckBox.Checked = isPaused;
}
```

### code snippet TimerRibbon.cs

The other component in this solution is the TimerDisplayPane user control that is used in the task pane. The layout of this control is shown in Figure 49-14.

This control includes a button, a label, and a list box — not the most exciting of displays, although it would be simple enough to replace it with, for example, a pretty WPF control.

The code for the control keeps a local reference to the document timers, which is set in the constructor:

```
public partial class TimerDisplayPane : UserControl
{
    private Dictionary<string, DocumentTimer> documentEditTimes;
    public TimerDisplayPane()
    {
        InitializeComponent();
    }
    public TimerDisplayPane(Dictionary<string, DocumentTimer> documentEditTimes) : this()
    {
        // Store reference to edit times
        this.documentEditTimes = documentEditTimes;
    }
```

![](img/70ec1e507fa16a933b9a183760a019c9_1610_0.png)

### FIGURE 49-14

### code snippet TimerDisplayPane.cs

The button event handler calls the RefreshDisplay() method to refresh the timer display:

```
private void refreshButton_Click(object sender, EventArgs e)
{
    RefreshDisplay();
}
```

The RefreshDisplay() method is also called from ThisAddIn, as you saw earlier. It is a surprisingly complicated method considering what it does. It also checks the list of monitored documents against the list of loaded documents and corrects any problems. This sort of code is often necessary in VSTO applications, as the interface with the COM Office object model occasionally doesn't work quite as it should. The rule of thumb here is to code defensively.

The method starts by clearing the current list of timers in the timerList list box:

```
internal void RefreshDisplay()
{
    // Clear existing list
    // this.timerList.Items.Clear();
}
```

Next, the monitors are checked. The method iterates through each document in the Globals.ThisAddIn.Application.Documents collection and determines if the document is monitored, unmonitored, or monitored but has a name change since the last refresh.

Finding monitored documents simply involves checking the document name against the document names in the documentEditTimes collection of keys:

```
// Ensure all docs are monitored
foreach (Word.Document doc in Globals.ThisAddIn.Application.Documents)
{
    bool isMonitored = false;
    bool requiresNameChange = false;
    DocumentTimer oldTimer = null;
    string oldName = null;
}
```

```
foreach (string documentName in documentEditTimes.Keys)
{
    if (doc.Name == documentName)
    {
        isMonitored = true;
        break;
    }
}
```

If the names don't match, then the document references are compared, which enables you to detect name changes to documents, as shown in the following code:

```
else
{
    if (documentEditTimes[documentName].Document == doc)
    {
        // Monitored, but name changed!
        oldName = documentName;
        oldTimer = documentEditTimes[documentName];
        isMonitored = true;
        realNameChange = true;
        break;
    }
}
```

For unmonitored documents, a new monitor is created:

```
// Add monitor if not monitored
if (!isMonitored)
{
    Globals.ThisAddIn.MonitorDocument(doc);
}
```

Whereas documents with name changes are re-associated with the monitor used for the old named document:

```
// Rename if necessary
if (requiresNameChange)
{
    documentEditTimes.Remove(oldName);
    documentEditTimes.Add(doc.Name, oldTimer);
}
```

After reconciling the document edit timers, a list is generated. This code also detects whether referenced documents are still loaded, and pauses the timer for documents that aren't by setting the IsActive property to false. Again, this is defensive programming.

```
// Create new list
foreach (string documentName in documentEditTimes.Keys)
{
    // Check to see if doc is still loaded
    bool isLoaded = false;
    foreach (Word.Document doc in
        Globals.ThisAddIn.Application.Documents)
    {
        if (doc.Name == documentName)
        {
            isLoaded = true;
            break;
        }
    }
}
