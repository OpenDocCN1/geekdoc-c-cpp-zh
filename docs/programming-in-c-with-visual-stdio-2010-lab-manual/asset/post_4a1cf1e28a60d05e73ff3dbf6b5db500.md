
- The cursor moves to the opening brace at the start of the body of the while loop.

6. Examine the value of the line variable. It should be 1.2543,0.342. This is the text from the first line of the DataFile.txt file. The Console.ReadLine statement in the while statement reads this text from the file:

- In the Locals window, verify that the value of line is 1.2543,0.342.

7. Step into the next statement:

- On the Debug menu, click Step Into, or press F11.

The cursor moves to the line in the following code example.

```
line = line.Replace(",", " y:");
```

8. Step into the next statement:

- On the Debug menu, click Step Into, or press F11.

9. Examine the value of the line variable. It should now be 1.2543 y:0.342. This is the result of calling the Replace method and assigning the result back to line:

- In the Locals window, verify that the value of line is 1.2543 y:0.342.

10. Step into the next statement:

- On the Debug menu, click Step Into, or press F11.

11. Examine the value of the line variable. It should now be x:1.2543 y:0.342\n. This is the result of prefixing the text "x:" to line and suffixing a newline character:

- In the Locals window, verify that the value of line is x:1.2543 y:0.342\n.

12. Step into the next statement:

- On the Debug menu, click Step Into, or press F11.

The cursor moves to the closing brace at the end of the while loop.

13. In the Immediate window, examine the value of the Text property of the formattedText TextBlock control. It should contain the same text as the line variable:

**Note:** If the Immediate window is not visible, press CTRL+ALT+I.

a. In the Immediate window, type the expression in the following code example (including the question mark), and then press ENTER.

```
?formattedText.Text
```

b. Verify that the text "x:1.2543 y:0.342\n" is displayed.

14. Set another breakpoint at the end of the while loop:

Right-click the closing brace at the end of the while loop, point to Breakpoint, and then click Insert Breakpoint.

15. Continue the program running for the next iteration of the while loop. It should stop when it reaches the breakpoint at the end of the loop:

On the Debug menu, click Continue, or press F5.

16. Examine the value of the line variable. It should now be x:32525.7639 y:99811.9463\n. This is the data from the second line of DataFile.txt:

In the Locals window, verify that the value of line is x:32525.7639 y:99811.9463\n.

17. In the Immediate window, examine the value of the Text property of the formattedText TextBlock control again. It should now contain the formatted results from the first two lines of DataFile.txt:

a. In the Immediate window, on a blank line after the previous results, type the expression in the following code example (including the question mark), and then press ENTER.

```
?formattedText.Text
```

b. Verify that the text "x:1.2543 y:0.342\n x:32525.7639 y:99811.9463\n" is displayed.

18. Remove the breakpoint from the end of the while loop:

Right-click the closing brace at the end of the while loop, point to Breakpoint, and then click Delete Breakpoint.

19. Continue the program running. The Window_Loaded method should now run to completion and display the MainWindow window. The TextBlock control should contain all of the data from DataFile.txt, formatted correctly:

a. On the Debug menu, click Continue, or press F5.

b. Verify that the TextBlock control displays the formatted results for every line in the DataFile.txt file.

20. Close the MainWindow window, and then return to Visual Studio.

## Exercise 4: Generating Documentation for an Application

### Task 1: Open the starter project

- In Visual Studio, open the WPF Application solution located in the E:\Labfiles\Lab 1\Ex4\Starter folder. This solution is a working copy of the solution from Exercise 2:

a. In Visual Studio, on the File menu, point to Open, and then click Project/Solution.

b. Move to the E:\Labfiles\Lab 1\Ex4\Starter folder, click WpfApplication.sln, and then click Open.

### Task 2: Add XML comments to the application

1. Display the MainWindow.xaml.cs file:

- In Solution Explorer, expand MainWindow.xaml, and then double-click MainWindow.xaml.cs.

2. Add the XML comment in the following code example before the MainWindow class declaration.

```
/// <summary>
/// WPF application to read and format data
/// </summary>
```

3. Add the XML comment in the following code example before the MainWindow constructor.

```
/// <summary>
/// Constructor for MainWindow
/// </summary>
```

4. Add the XML comment in the following code example before the testButton_Click method.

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
```

6. Save MainWindow.xaml.cs.

### Task 3: Generate an XML comments file

1. Set the project properties to generate an XML documentation file when the project is built:

a. In Solution Explorer, right-click the WpfApplication project, and then click Properties

b. On the Build tab, select the XML Documentation file check box, and then verify that the file name is set to: bin\Debug\comments.XML.

c. On the File menu, click Save All.

d. Close the WpfApplication properties window.

2. Build the solution, and then correct any errors:

- On the Build menu, click Rebuild Solution.

3. Verify that an XML comments file called comments.xml has been generated in the E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug folder, and then examine it:

a. Using Windows Explorer, move to the E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug folder.

b. Double-click the comments.xml file. The file should be displayed in Internet Explorer. Verify that it contains the text for the XML comments that you added to the WPF application (it will also contain other comments that Visual Studio has generated).

c. Close Internet Explorer.

4. Copy the comments.xml file to the E:\Labfiles\Lab 1\Ex4\Helpfile folder.

### Task 4: Generate a .chm file

1. Open a Windows Command Prompt window as Administrator. The Administrator password is Pa$$w0rd:

a. Click Start, point to All Programs, click Accessories, right-click Command Prompt, and then click Run as administrator.

b. In the User Account Control dialog box, in the Password text box, type Pa$$w0rd and then click Yes.

2. Move to the E:\Labfiles\Lab 1\Ex4\HelpFile folder.

3. Use Notepad to edit the builddoc.cmd script, and then verify that the input variable is set to "E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe".

a. In the Command Prompt window, type the command in the following code example.

```
notepad builddoc.cmd
```

b. Verify that Line 13 looks like the following code example.

```
set input="E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"
```

c. Close Notepad.

4. Run the builddoc.cmd script:

a. In the Command Prompt window, type the command in the following code example.

```
builddoc.cmd
```

b. Press ENTER when the script prompts you to do so.

5. Open the test.chm file that the builddoc.cmd script generates:

a. Using Windows Explorer, move to the E:\Labfiles\Lab 1\Ex4\HelpFile\Output folder.

b. Double-click the test.chm file.

6. Browse documentation that is generated for your application, and then close test.chm.
