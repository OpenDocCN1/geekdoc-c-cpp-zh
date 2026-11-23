Figure 25-16 shows your custom document in Word. Note a few things about the running application at this point. First, the tab Add-Ins is set to display the custom ribbon bar. This isn’t an error; even though you have created a custom VSTO Document solution, the customizations you made to the ribbon bar were automatically placed in this section.

Next, Figure 25-16 also captures the message box that was added to the BeforeSave event earlier. Because the Save button in the upper-left corner of the title bar was selected, the event was fired. Below this you see the custom smart graphics that were added to the document itself. So far, so good, but where is the document’s actions pane?

Unlike the ribbon bar, which is automatically associated with your custom document when you add it to your project, the document actions pane needs to be manually associated with your document. As a result, Figure 25-16 does not show your custom actions pane, so your next step is to add that pane to your document, and in this case have it shown or hidden based on the selection of the toggle button added to the ribbon bar. Close the running document and return to Visual Studio once the debugger has stopped.

# ## Activating the Actions Pane

If you choose to view all files in your project, you can select and open your DocActionPane_Designer.vb source file. Within this file you’ll find that your DocActionPane class inherits from System.Windows.Forms.UserControl. That’s right; the document actions pane is just a customized user control.

Knowing this tells you that you can in fact include not only individual controls, but also panel controls, such as a tab panel, or other custom user controls in this display area. More important, you can take a user control that you might be using in your current application logic and use it with no significant changes within the document’s actions pane. However, anticipating your probable question, the reason the panel doesn’t show up is that both Word and Excel expect you to associate a user control with the ActionsPane property of your document.

Because the actions pane is actually open for use by any user control in your project, it is up to you to tell Word which control to assign. View the code for your document in the ThisDocument.vb file. Earlier you saw that the template created the Startup event handler by default. Add to this handler the following line:

```
```vb
Private Sub ThisDocument_Startup() Handles Me.Startup
    ActionsPane.Controls.Add(New DocActionPane())
End Sub
```
```

Code snippet fromThisDocument.vb

That line of code takes the built-in actions pane associated with your document and adds a control to that pane. Of course, you could also add items such as buttons and text boxes directly to your document’s actions pane. However, as the control you added demonstrated, the preferred method is to create a custom user control and add this one control to the embedded actions pane in your document. The New DocActionPane() literally creates a new instance of your user control and places it onto the actions pane.

However, this isn’t very flexible, in that you want users to be able to show or hide that pane. Instead of relying on the built-in controls for displaying or hiding the pane, you want to be able to toggle the actions pane on and off, which is why you have already added a button to the ribbon. That means customizing the Click handler for your toggle button. Before leaving the ThisDocument.vb display, make sure you close this file’s editor so that later you’ll be able to get to the document itself.

Next, select DocRibbon and double-click your button to add an event handler for your ToggleButton1 control’s Click event. This is where you want to alter the status of your actions pane’s display. The way to access the actions pane from the ribbon bar is through the application’s Globals collection. Within VSTO you’ll find a reference to the current document or workbook within this collection. From here you have access to objects such as the actions pane. In fact, you can type Globals.ThisDocument.ActionsPane to get access to the actions pane to which you assigned your user control.