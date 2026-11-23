raised when the window for the task pane that was in the document is accessed, so the method also checks for the ArgumentNullException that indicates this:

```
```csharp
private void AddTaskPaneToWindow(Word.Window Wn)
{
    // Check for task pane in window
    Tools.CustomTaskPane docPane = null;
    Tools.CustomTaskPane paneToRemove = null;
    foreach (Tools.CustomTaskPane pane in timerDisplayPanes)
    {
        try
        {
            if (pane.Window == Wn)
            {
                docPane = pane;
                break;
            }
        }
        catch (ArgumentNullException)
        {
            // pane.Window is null, so document1 has been unloaded.
            paneToRemove = pane;
        }
    }
```
```

If an exception is thrown, then the offending task pane is removed from the collection:

```
```csharp
// Remove pane if necessary
timerDisplayPanes.Remove(paneToRemove);
```
```

If no task pane was found for the window, then the method finishes by adding one:

```
```csharp
// Add task pane to doc
if (docPane == null)
{
    Tools.CustomTaskPane pane = this.CustomTaskPanes.Add(
        new TimerDisplayPane(document.EditTimes),
        "Document Edit Timer");
    timerDisplayPanes.Add(pane);
    pane.VisibleChanged +=
        new EventHandler(timerDisplayPane_VisibleChanged);
}
```
```

The added task pane is an instance of the TimerDisplayPane class. You will look at this class shortly. It is added with the name “Document Edit Timer.” Also, an event handler is added for the VisibleChanged event of the CustomTaskPane that you obtain after calling the CustomTaskPanes.Add() method. This enables you to refresh the display when it first appears:

```
```csharp
private void timerDisplayPane_VisibleChanged(object sender, EventArgs e)
{
    // Get task pane and toggle visibility
    Tools.CustomTaskPane taskPane = (Tools.CustomTaskPane)sender;
    if (taskPane.Visible)
    {
        TimerDisplayPane timerControl = (TimerDisplayPane)taskPane.Control;
        timerControl.RefreshDisplay();
    }
}
```
```

The TimerDisplayPane class exposes a RefreshDisplay() method that is called in the preceding code. This method, as its name suggests, refreshes the display of the timerControl object.

Next, there is the code that ensures that all documents are monitored. First, when a new document is created, the eventInterface_NewDocument() event handler is called, and the document