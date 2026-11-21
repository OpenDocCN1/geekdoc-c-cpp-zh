# Windows Common Dialog Boxes

The BellRingers application now lets you save member information, but it always saves data to the same file, overwriting anything that is already there. Now is the time to address this issue.

A number of everyday tasks require the user to specify the same information, regardless of the functionality of the application that the user is running. For example, if the user wants to open or save a file, the user is usually asked which file to open or where to save it. You might have noticed that the same dialog boxes are used by many different applications. This is not a result of a lack of imagination by applications developers; it is just that this functionality is so common that Microsoft has standardized it and made it available as a “common dialog box”—a component supplied with the Microsoft Windows operating system that you can use in your own applications. The Microsoft .NET Framework class library provides the OpenFileDialog and SaveFileDialog classes, which act as wrappers for these common dialog boxes.

# Using the SaveFileDialog Class

In the following exercise, you will use the SaveFileDialog class. In the BellRingers application, when the user saves details to a file, you will prompt the user for the name and location of the file by displaying the Save File common dialog box.

Use the SaveFileDialog class

+   1. In the Code and Text Editor window displaying MainWindow.xaml.cs, add the following using statement to the list at the top of the file:

```
using Microsoft.Win32;
```

The SaveFileDialog class is in the Microsoft.Win32 namespace (even on 64-bit versions of the Windows operating system).

+   2. Locate the saveMember_Click method, and add the code shown in bold to the start of this method, replacing YourName with the name of your account on your computer:

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    SaveFileDialog saveDialog = new SaveFileDialog();
    saveDialog.DefaultExt = ".txt";
    saveDialog.AddExtension = true;
    saveDialog.FileName = "Members";
    saveDialog.InitialDirectory = @"C:\Users\YourName\Documents\";
    saveDialog.OverwritePrompt = true;
    saveDialog.Title = "Bell Ringers";
    saveDialog.ValidateNames = true;
    ...}
```