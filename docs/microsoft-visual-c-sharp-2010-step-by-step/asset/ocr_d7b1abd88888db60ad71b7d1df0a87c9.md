11. Double-click the file, and verify that it contains the details of the member that you added. Close Notepad when you have finished.

You can use a similar technique for opening a file: create an OpenFileDialog object, activate it by using the ShowDialog method, and retrieve the FileName property when the method returns if the user has clicked the Open button. You can then open the file, read its contents, and populate the fields on the screen. For more details on using the OpenFileDialog class, consult the MSDN Library for Visual Studio 2010.

# Improving Responsiveness in a WPF Application

The purpose of the WPF libraries is to provide a foundation for building applications that provide graphical user interfaces. Consequently, WPF applications are inherently interactive. When a user runs a WPF application, she might visit the controls that form the user interface in almost any order. You have seen that your application responds to the user performing operations such as clicking buttons, typing text into boxes, or selecting menu items by using code that runs when the corresponding events are triggered. However, what happens if the code that responds to an event takes a long time to run? For example, suppose the BellRingers application saved its data to a remote database located somewhere over the Internet. It might take several seconds to actually transmit this data and store it. What effect might this delay have on the usability of your application?

In the next exercise, you will simulate this scenario and see the results.

Simulate a long-running event handler in a WPF application

+   1. In Visual Studio, switch to the Code and Text Editor window displaying the MainWindow.xaml.cs file.

+   2. Add the following using statement to the list at the top of the file.
+   using System.Threading;

+   3. Add the following statement shown in bold to the using statement that writes the member data to the file specified by the user:

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    ...
    if (saveDialog.ShowDialog().Value)
    {
        using (StreamWriter writer = new StreamWriter(saveDialog.FileName))
        {
            ...
            Thread.Sleep(10000);
            MessageBox.Show("Member details saved", "Saved");
        }
    }
}
```