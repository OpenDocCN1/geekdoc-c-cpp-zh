# Code to Display the Dialog

The code to display the dialog goes in the handler for the Pen Width menu item. So, in which class should you implement this handler? The CSketchView class is a candidate for dealing with pen widths, but following the previous logic with colors and elements, it would be sensible to have the current pen width selection in the document, so the handler should go in the CSketchDoc class.

Right-click the Width menu item in the Resource View pane for the IDR_SketchTYPE menu and select Add Event Handler from the pop-up. You can then create a function for the COMMAND message handler corresponding to ID_PEN_WIDTH in the CSketchDoc class. Now edit this handler and enter the following code:

```
// Handler for the pen width menu item
void CSketchDoc::OnPenWidth()
{
    CPenDialog dlgDlg;    // Create a local dialog object

    // Display the dialog as modal
    dlgDlg.DoModal();
}
```

There are just two statements in the handler at the moment. The first creates a dialog object that is automatically associated with your dialog resource. You then display the dialog by calling the DoModal() function for the dlgDlg object.

Because the handler creates a CPenDialog object, you must add a #include directive for PenDialog.h to the beginning of SketchDoc.cpp (after the #include directives for stdafx.h and Sketch.h); otherwise, you'll get compilation errors when you build the program. After you've done that, you can build Sketcher and try out the dialog. It should appear when you click the pen-width toolbar button. Of course, if the dialog is to do anything, you still have to add the code to support the operation of the controls; to close the dialog, you can use either of the buttons or the close icon in the title bar.

# Code to Close the Dialog

The OK and Cancel buttons (and the close icon on the title bar) already close the dialog. The handlers to deal with the BN_CLICKED event handlers for the OK and Cancel button controls have been implemented for you. However, it's useful to know how the action of closing the dialog is implemented, in case you want to do more before the dialog is finally closed, or if you are working with a modeless dialog.

The CDialog class defines the OnOK() method that is called when you click the default OK button, which has IDOK as its ID. This function closes the dialog and causes the DoModal() method to return the ID of the default OK button, IDOK. The OnCancel() function is called when you click the default Cancel button in the dialog; this closes the dialog, and DoModal() returns the button ID, which is IDCANCEL. You can override either or both of these functions in your dialog class to do what you want. You just need to make sure you call the corresponding base class function at the end of your function implementation. You'll probably remember that by now you can add an override class by clicking the override button in the Properties window for the class.

For example, you could implement an override for the OnOK() function as follows: