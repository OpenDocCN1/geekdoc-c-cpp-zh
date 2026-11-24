```
/// <summary>
/// Read a line of data entered by the user.
/// Format the data and display the results in the
/// formattedText TextBlock control.
/// </summary>
```

```
/// <summary>
/// <param name="sender"></param>
/// <param name="e"></param>
/// </summary>
```

5. Add the XML comment in the following code example before the Window_Loaded method.

```
/// <summary>
/// After the Window has loaded, read data from the standard input.
/// Format each line and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
/// </summary>
```

6. Save MainWindow.xaml.cs.

# Task 3: Generate an XML comments file

+   1. Set the project properties to generate an XML documentation file when the project is built:
+   a. In Solution Explorer, right-click the WpfApplication project, and then click Properties
+   b. On the Build tab, select the XML Documentation file check box, and then verify that the file name is set to: bin\Debug\comments.XML.
+   c. On the File menu, click Save All.
+   d. Close the WpfApplication properties window.

+   2. Build the solution, and then correct any errors:
+   • On the Build menu, click Rebuild Solution.

+   3. Verify that an XML comments file called comments.xml has been generated in the E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug folder, and then examine it: