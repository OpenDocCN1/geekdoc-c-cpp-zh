The ThisAddIn class also maintains a list of CustomTaskPane objects (as noted earlier, one is required for each window in Word):

```
private List<Tools.CustomTaskPane> timerDisplayPanes;
```

When the add-in starts, the ThisAddIn_Startup() method performs several tasks. First, it initializes the two collections:

```
private void ThisAddIn_Startup(object sender, System.EventArgs e)
{
    // Initialize timers and display panels
    documentEditTimes = new Dictionary<string, DocumentTimer>();
    timerDisplayPanes = new List<Microsoft.Office.Tools.CustomTaskPane>();
}
```

Next, it adds several event handlers through the ApplicationEvents4_Event interface:

```
// Add event handlers
Word.ApplicationEvents4_Event eventInterface = this.Application;
eventInterface.DocumentOpen += new Microsoft.Office.Interop.Word
    .ApplicationEvents4_DocumentOpenEventHandler(
    ApplicationEvents4_DocumentOpen);
eventInterface.DocumentNew += new Microsoft.Office.Interop.Word
    .ApplicationEvents4_NewDocumentEventHandler(
    ApplicationEvents4_NewDocument);
eventInterface.DocumentClose += new Microsoft.Office.Interop.Word
    .ApplicationEvents4_DocumentBeforeCloseEventHandler(
    ApplicationEvents4_DocumentBeforeClose);
eventInterface.WindowActivate += new Microsoft.Office.Interop.Word
    .ApplicationEvents4_WindowActivateEventHandler(
    ApplicationEvents4_WindowActivate);
```

These event handlers are used to monitor documents as they are opened, created, and closed, and also to ensure that the Pause check box is kept up-to-date on the ribbon. This latter functionality is achieved by keeping track of window activations with the WindowActivate event.

The last task performed in this event handler is to start monitoring the current document and add the custom task panel to the window containing the document:

```
// Start monitoring active document
MonitorDocument(this.Application.ActiveDocument);
AddTaskPaneToWindow(this.Application.ActiveDocument.ActiveWindow);
}
```

The MonitorDocument() utility method adds a timer for a document:

```
internal void MonitorDocument(Word.Document Doc)
{
    // Monitor doc
    documentEditTimes.Add(Doc.Name, new DocumentTimer
    {
        Document = Doc,
        EditTime = new TimeSpan(0),
        IsActive = true,
        LastActive = DateTime.Now
    });
}
```

This method simply creates a new DocumentTimer for the document. The DocumentTimer references the document, has zero edit time, is active, and was made active at the current time. It then adds this timer to the documentEditTimes collection and associates it with the document name.

The AddTaskPaneToWindow() method adds the custom task pane to a window. This method starts by checking the existing task panes to ensure that there isn't one in the window already. Also, one other strange feature of Word is that if you immediately open an old document after loading the application, the default Document1 document vanishes, without raising a close event. This can lead to an exception being