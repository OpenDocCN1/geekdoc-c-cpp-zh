+   3. Click Open File.
+   
+   The Open dialog box opens.

+   4. Move to the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 5\\WhileStatement\\ WhileStatement folder in your Documents folder.

+   5. Select the file MainWindow.xaml.cs, and then click Open.
+   
+   The name of the file, MainWindow.xaml.cs, appears in the small text box on the form, but the contents of the file MainWindow.xaml.cs do not appear in the large text box. This is because you have not yet implemented the code that reads the contents of the file and displays it. You will add this functionality in the following steps.

+   6. Close the form and return to Visual Studio 2010.

+   7. Display the code for the file MainWindow.xaml.cs in the Code and Text Editor window, and locate the openFileDialogFileOk method.
+   
+   This method runs when the user clicks the Open button after selecting a file in the Open dialog box. The body of the method is currently implemented as follows:

```
private void openFileDialogFileOk(object sender, System.ComponentModel.CancelEventArgs e)
{
    string fullPathname = openFileDialog.FileName;
    FileInfo src = new FileInfo(fullPathname);
    filename.Text = src.Name;

    // add while loop here
}
```

The first statement declares a string variable called fullPathname and initializes it to the FileName property of the openFileDialog object. This property contains the full name (including the folder) of the source file that the user selected in the Open dialog box.

> Note The openFileDialog object is an instance of the OpenFileDialog class. This class provides methods that you can use to display the standard Windows Open dialog box, select a file, and retrieve the name and path of the selected file. This is one of a number of classes provided in the .NET Framework Class Library that you can use to perform common tasks that require the user to select a file. These classes are collectively known as the Common Dialog classes. You will learn more about them in Chapter 23, “Gathering User Input.”

The second statement declares a FileInfo variable called src and initializes it to an object that represents the file selected in the Open dialog box. (FileInfo is a class provided by the Microsoft .NET Framework that you can use to manipulate files.)

The third statement assigns the Text property of the filename control to the Name property of the src variable. The Name property of the src variable holds the name