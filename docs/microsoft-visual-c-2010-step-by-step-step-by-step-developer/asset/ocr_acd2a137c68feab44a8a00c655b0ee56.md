3. On the Debug menu, click Start Without Debugging.
A Windows Presentation Foundation (WPF) form appears.

4. On the form, click Open File.

5. In the Open dialog box, move to the \Microsoft Press\Visual CSharp Step By Step\ Chapter 14\UsingStatement\UsingStatement folder in your Documents folder, and select the MainWindow.xaml.cs source file.
This is the source file for the application itself.

6. Click Open.

The contents of the file are displayed in the form, as shown here:

![](bbox=[0.2, 0.31, 0.73, 0.62])

7. Close the form to return to Visual Studio 2010.

8. Open the MainWindow.xaml.cs file in the Code and Text Editor window, and then locate the openFileDialog1FileOk method.

The method looks like this:

```
private void openFileDialog1FileOk(object sender,
    System.ComponentModel.CancelEventArgs e)
{
    string fullPathname = openFileDialog1.FileName;
    FileInfo src = new FileInfo(fullPathname);
    fileName.Text = src.Name;
    source.Clear();

    TextReader reader = new StreamReader(fullPathname);
    string line;
    while ((line = reader.ReadLine()) != null)
```