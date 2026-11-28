First of all, we are using class Action to program the behavior of the menu item. Next, we use FileChooser.showOpenDialog dialog to allow the user to select the file to be opened. The response FileChooser.Result. Approve means that the user has successfully chosen a file. The responses FileChooser.Result.Cancel and FileChooser.Result.Error are useful to check whether the user has not selected a file (for example, presses the Cancel button) or whether some error has happened, respectively. Method selectedFile returns the File that the user has selected. Class Source provides an iterable representation of input files and this is why we are able to use the file in a for comprehension. Method getLines returns string iterator, that is, a structure that allows the iteration over a sequence of elements, which in our case are the lines of the input file including the line ending character. Method Source.fromFile creates an iterator from, among others, a File. Member backup is user defined and it is used to check whether the contents have been modified since the last save operation took place.

Programming the behavior of a menu item Save is more involved. We have to distinguish two different cases – one where the contents of the text area have not been saved before (i.e., the user has typed something) and one where the user has opened a file in order to modify it. The first case can be handled by the following code snippet:

```
menu_file.contents += new MenuItem(Action("Save") {
if (currentFile == null) {
if (fileIO.showSaveDialog(menuBar) ==
FileChooser.Result.Approve) {
currentFile = fileIO.selectedFile
var out =
new java.io.OutputStreamWriter(
new java.io.BufferedOutputStream(
new java.io.FileOutputStream(currentFile)))
backup = editor.text
out.write(backup); out.flush(); out.close()
}
}
}
```

The user-defined member currentFile holds an instance of a File that corresponds to the file that has been opened or to the file to which the program has just saved data. If currentFile is null, then the user must choose the output file where the data will be stored. This is done with FileChooser.showSaveDialog, whose argument is the parent component of the component that invokes this method.