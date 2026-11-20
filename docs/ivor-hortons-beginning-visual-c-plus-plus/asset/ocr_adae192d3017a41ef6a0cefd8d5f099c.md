# # Dealing with Closing the Form

At the moment, you can close the application by clicking on the close icon in the top-right corner of the form. This will close the application and lose the current sketch, if there is one. You really want to provide the possibility of saving the sketch before the application shuts down. Add a FormClosing event handler for the form by displaying the Property window for the form and double-clicking the FormClosing event. You can implement the event handler like this:

```
private: System::Void Form1_FormClosing(
                         System::Object^  sender, System::Windows::Forms::FormClosingEventArgs^  e)
{
     SaveSketchCheck();
}
```

You just call SaveSketchCheck() to provide for the sketch being saved when necessary. That's all there is to it.

# # Supporting the Toolbar Buttons

The toolbar buttons for saving and opening files and creating a new sketch do nothing at the moment. However, to make them work is trivial. All you have to do is to select the Click event handler for the File menu item corresponding to a button as the event handler for the button.

You now have a version of CLR Sketcher with saving and retrieving sketches fully operational.

# # Printing a Sketch

You have a head start on printing a sketch because the Toolbox provides five components that support printing operations, including a page setup dialog and print and print preview dialogs.

To print a sketch, you create an instance of the PrintDocument component, implement a PrintPage event handler for the PrintDocument, and call the Print function for the PrintDocument object to actually print the sketch. Of course, you also need to create Click event handlers for the menu items that are involved and display a few dialogs along the way, but let's start with the PrintDocument component.

# # Using the PrintDocument Component

Drag a PrintDocument component from the Toolbox window to the form in the Design window. This adds a PrintDocument member to the Form1 class. If you display the Properties window for the PrintDocument object, you can change the value of its (name) property to PrintDocument.

Click the Events button and double-click the PrintPage event to create a handler for it. The PrintPageEventArgs^ parameter has a Graphics property that supplies a Graphics object that you can use to draw the sketch ready for printing, like this:

```
private: System::Void printDocument1_PrintPage(
                         System::Object^  sender, System::Drawing::Printing::PrintPageEventArgs^  e)
{
     Sketch->Draw(e->Graphics);
}
```