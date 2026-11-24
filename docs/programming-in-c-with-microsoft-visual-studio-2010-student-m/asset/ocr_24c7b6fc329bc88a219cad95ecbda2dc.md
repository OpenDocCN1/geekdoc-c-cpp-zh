# Task 4: Modify the application to read data from a file

+   1. Create an event handler for the `Window_Loaded` event. This event occurs when the window is about to be displayed, just after the application has started up:
+      a. Display the MainWindow.xaml file.
+      b. Click the title bar of the MainWindow window.
+      c. In the Properties window, click the Events tab.
+      d. In the list of events, double-click the Loaded event.

+   2. In the event-handler method, add the code shown in bold in the following code example.

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Buffer to hold a line read from the file on standard input
    string line;

    // Loop until the end of the file
    while ((line = Console.ReadLine()) != null)
    {
        // Format the data in the buffer
        line = line.Replace("", " y:");
        line = "x:" + line + "\n";
        // Put the results into the TextBlock
        formattedText.Text += line;
    }
}
```

This code reads text from the standard input, formats it in the same manner as Exercise 1, and then appends the results to the end of the TextBlock control. It continues to read all text from the standard input until end-of-file is detected.

Notice that you can use the += operator to append data to the Text property of a TextBlock control, and you can add the newline character ("\n") between lines for formatted output to ensure that each item appears on a new line in the TextBlock control.

+   3. Perform the following steps to modify the project settings to redirect standard input to come from the DataFile.txt file. A copy of this file is available in the E:\Labfiles\Lab 1\Ex2\Starter folder:
+      a. In Solution Explorer, right-click the WpfApplication project, point to Add, and then click Existing Item.