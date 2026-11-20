message box, and a MessageBoxButtons value that determines the buttons to be included in the message box. MessageBoxButtons is an enumeration that includes the members OK, OKCancel, AbortRetryIgnore, YesNoCancel, YesNo, and RetryCancel. If the value returned from the Show() function in the MessageBox class corresponds to the button clicked, you call the SaveSketch() function to allow it to save the sketch.

The OpenFileDialog class provides an OpenFile() function that returns a reference to the stream encapsulating the file selected in the dialog. You deserialize the sketch from the file by calling the Deserialize() function for the formatter object, and close the stream. The sketch is obviously in a file, so you set the saved member of the sketch to true. You store the file name in sketchFilePath for use by subsequent save operations, and call Invalidate() to get the form repainted to display the sketch you have just loaded.

# Implementing the File New Operation

The File > New menu item should create a new empty sketch, but only after checking that the current sketch has been saved. Add a Click event handler for the menu item and implement it like this:

```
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
```

The implementation is very simple. You call SaveSketchCheck() to check whether the current sketch needs to be saved and provide the opportunity for the user to do so. You then create a new Sketch object, rest the sketchFilePath member, and redraw the client area by calling Invalidate(), then Update().

Add SaveSketchCheck() as a private member of the Form1 class and implement it like this:

```
```cpp
void SaveSketchCheck()
{
    if(!sketch->saved)
    {
        String^ message = L"The current sketch is not saved.\nSave the current sketch?";
        String^ caption = L"Sketch Not Saved";
        MessageBoxButtons buttons = MessageBoxButtons::YesNo;
        // Displays the MessageBox to warn about unsaved sketch
        // ( MessageBox::Show(this, message, caption, buttons) ==
        System::Windows::Forms::DialogResult::Yes)
        {
            SaveSketch();
        }
    }
}
```
```