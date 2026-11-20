
message box, and a MessageBoxButtons value that determines the buttons to be included in the message box. MessageBoxButtons is an enumeration that includes the members OK, OKCancel, AbortRetryIgnore, YesNoCancel, YesNo, and RetryCancel. If the value returned from the Show() function in the MessageBox class corresponds to the button clicked, you call the SaveSketch() function to allow it to save the sketch.

The OpenFileDialog class provides an OpenFile() function that returns a reference to the stream encapsulating the file selected in the dialog. You deserialize the sketch from the file by calling the Deserialize() function for the formatter object, and close the stream. The sketch is obviously in a file, so you set the saved member of the sketch to true. You store the file name in sketchFilePath for use by subsequent save operations, and call Invalidate() to get the form repainted to display the sketch you have just loaded.

## Implementing the File New Operation

The File > New menu item should create a new empty sketch, but only after checking that the current sketch has been saved. Add a Click event handler for the menu item and implement it like this:

```cpp
private: System::Void newToolStripMenuItem_Click(
    System::Object^ sender, System::EventArgs^ e)
{
    SaveSketchCheck();
    sketch = gcnew Sketch();
    sketchFilePath = nullptr;
    Invalidate();
    Update();
}
```

The implementation is very simple. You call SaveSketchCheck() to check whether the current sketch needs to be saved and provide the opportunity for the user to do so. You then create a new Sketch object, reset the sketchFilePath member, and redraw the client area by calling Invalidate(), then Update().

Add SaveSketchCheck() as a private member of the Form1 class and implement it like this:

```cpp
void SaveSketchCheck()
{
    if(!sketch->saved)
    {
        String^ message = L"The current sketch is not saved.\nSave the current sketch?";
        String^ caption = L"Sketch Not Saved";
        MessageBoxButtons buttons = MessageBoxButtons::YesNo;
        if(MessageBox::Show(this, message, caption, buttons) == System::Windows::Forms::DialogResult::Yes)
        {
            SaveSketch();
        }
    }
}
```

## Dealing with Closing the Form

At the moment, you can close the application by clicking on the close icon in the top-right corner of the form. This will close the application and lose the current sketch, if there is one. You really want to provide the possibility of saving the sketch before the application shuts down. Add a FormClosing event handler for the form by displaying the Property window for the form and double-clicking the FormClosing event. You can implement the event handler like this:

```cpp
private: System::Void Form1_FormClosing(
                         System::Object^  sender, System::Windows::Forms::FormClosingEventArgs^  e)
{
     SaveSketchCheck();
}
```

You just call SaveSketchCheck() to provide for the sketch being saved when necessary. That's all there is to it.

## Supporting the Toolbar Buttons

The toolbar buttons for saving and opening files and creating a new sketch do nothing at the moment. However, to make them work is trivial. All you have to do is to select the Click event handler for the File menu item corresponding to a button as the event handler for the button.

You now have a version of CLR Sketcher with saving and retrieving sketches fully operational.

## Printing a Sketch

You have a head start on printing a sketch because the Toolbox provides five components that support printing operations, including a page setup dialog and print and print preview dialogs.

To print a sketch, you create an instance of the PrintDocument component, implement a PrintPage event handler for the PrintDocument, and call the Print function for the PrintDocument object to actually print the sketch. Of course, you also need to create Click event handlers for the menu items that are involved and display a few dialogs along the way, but let's start with the PrintDocument component.

## Using the PrintDocument Component

Drag a PrintDocument component from the Toolbox window to the form in the Design window. This adds a PrintDocument member to the Form1 class. If you display the Properties window for the PrintDocument object, you can change the value of its (name) property to PrintDocument.

Click the Events button and double-click the PrintPage event to create a handler for it. The PrintPageEventArgs^ parameter has a Graphics property that supplies a Graphics object that you can use to draw the sketch ready for printing, like this:

```cpp
private: System::Void printDocument1_PrintPage(
                         System::Object^  sender, System::Drawing::Printing::PrintPageEventArgs^  e)
{
     sketch->Draw(e->Graphics);
}
```

It couldn't be much easier, really, could it?

## Implementing the Print Operation

You need a print dialog to allow the user to select the printer and initiate printing, so drag a PrintDialog component from the Toolbox window to the form and change the (name) property value to printDialog. To associate the printDocument object with the dialog, select printDocument as the value of the Document property for the dialog from the drop-down list in the value column. Add a click event handler for the File ➤ Print menu item, and set this handler as the handler for the toolbar button for printing. All you have to do now is add code to the handler to display the dialog to allow printing:

```cpp
private: System::Void printToolStripMenuItem_Click(
                 System::Object^  sender, System::EventArgs^  e)
{
    if(printDialog->ShowDialog() == System::Windows::Forms::DialogResult::OK)
        printDocument->Print();
}
```

You display the dialog and, if the value returned from ShowDialog() is DialogResult::OK, you call the Print() function for the printDocument object to print the sketch. That's it! You added two lines of code here plus one line of code in the PrintPage event handler, and a basic printing capability for sketches is working.

Displaying the print dialog allows the user to choose the printer and change preferences for the print job before printing starts. Of course, you don't have to display the dialog to print the sketch. If you wanted to print the sketch immediately without displaying the dialog, you could just call the Print() function for the PrintDocument object.

## SUMMARY

In this chapter, you have implemented the capability to store a document on disk in a format that allows you to read it back and reconstruct its constituent objects using the serialization processes supported by MFC and the CLR. You have also implemented the capability to print sketches in the native C++ and C++/CLI versions of the Sketcher application. If you are comfortable with how serialization and printing work in the two versions of Sketcher, you should have little difficulty with implementing serialization and printing in any MFC or Windows Forms application.

## EXERCISES

You can download the source code for the examples in the book and the solutions to the following exercises from www.wrox.com.

- 1. Update the code in the OnPrint() function in Sketcher so that the page number is printed at the bottom of each page of the document in the form “Page n of m”, where n is the current page number and m is the total number of pages.

- 2. As a further enhancement to the CText class in Sketcher, change the implementation so that scaling works properly with text. (Hint: Look up the CreatePointFont() function in the online help.)

- 3. Modify CLR Sketcher so that the user can choose a custom color for elements. (Hint: This will involve adding a new menu item and toolbar button. Look in the Toolbox for help with custom color selection.)

- 4. Add a line type option to CLR Sketcher for a line style pattern that is two dashes, then two dots, then one dash, then one dot.
