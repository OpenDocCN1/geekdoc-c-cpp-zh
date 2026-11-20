The SavePenAndVectorData() function that is called immediately prior to serialization of an object sets up the penWidth, dashStyle, and pointsArray members ready for serialization. The RestorePenAndVectorData() function restores the pen and the vector container after a curve object has been deserialized. Don't forget to add the using declaration for the System::Runtime::Serialization namespace to Sketch.h and Elements.h.

# Implementing File Operations for a Sketch

The menu items and toolbar buttons for file operations are already in place in CLR Sketcher. If you double-click the Click event property in the Properties window for the File ➤ Save, File ➤ Save As..., and File ➤ Open menu items, you'll put the event handlers in place for all of them. Then just select the appropriate event handler from the drop-down list of values for the Click event for each of the toolbar buttons. All you have to do now is supply the code to make them do what you want.

# Creating Dialogs for File Operations

The Toolbox has standard dialogs for opening and saving files and you can use both of these. Drag an OpenFileDialog and a saveFileDialog from the Toolbox to the Design window for Form1. You can change the (name) property values to saveFileDialog and openFileDialog. Change the values for the Title properties for both dialogs to whatever you want displayed in the title bar. You can also change the FileName property in the saveFileDialog to sketch; this is the default file name that will be displayed when the dialog is first used. It's a good idea to define a folder that will hold your sketches, so create one now; you could use something like C:\CLR Sketches. You can specify the default directory as the value for the InitialDirectory property for both dialogs. Both dialogs have a Filter property that specifies the filters for the list of files that are displayed by the dialogs. The DefaultExt property specifies a default extension for files, so set this to ske. You can set the value for the Filter property for both dialogs to

```
"CLR Sketches|*.ske| All files|*.*."
```

The default value of 1 for the FilterIndex property determines that the first file filter applies by default. If you want the second file filter to apply, set the value for FilterIndex to 2. Verify that the values for the ValidateNames and overwritePrompt properties for the saveFileDialog have default values of true; this results in the user being prompted when an existing sketch is about to be overwritten.

# Recording the Saved State of a Sketch

Before you get into implementing the event handler for the File ➤ Save menu item, let's consider what the logic is going to be. When you click the File ➤ Save menu item, what happens depends on whether the current sketch has been saved before. If the sketch has never been saved, you want the file save dialog to be displayed; if the sketch has been saved previously, you just need to write the sketch to the file without displaying the dialog. To allow this to work, you need a way to record whether or not the sketch has been saved. One way to do this is to add a public member of type bool with the name saved to the Sketch class. You can initialize it to true in the Sketch class constructor because you don't want to save an empty sketch. Any change to a sketch should result in saved being set to false, and it should be set to true whenever the sketch is saved. The Form1_MouseUp() handler adds new elements to the sketch, so this needs to be updated:

```
private: System::Void Form1_MouseUp(System::Object^ sender, System::Windows::Forms::MouseEventArgs^ e)
```