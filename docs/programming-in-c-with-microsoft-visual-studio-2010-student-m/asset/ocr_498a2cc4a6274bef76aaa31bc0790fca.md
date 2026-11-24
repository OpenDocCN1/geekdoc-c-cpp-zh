2. Delete the comment, and then modify the line of code that calls the TextFileOperations.ReadTextFileContents method to call the TextFileOperations.ReadAndFilterTextFileContents method instead. Pass the fileName field as the parameter, and then save the result in the Text property of the editor TextBox control. Your code should resemble the following code example.

```
...
if (filename != string.Empty)
{
    // Call the new read file contents method
    editor.Text =
    TextFileOperations.ReadAndFilterTextFileContents(filename);
}
...
```

3. Build the solution and correct any errors:

+   - On the Build menu, click Build Solution.

4. Start the application without debugging:

+   - On the Debug menu, click Start Without Debugging.

5. In the MainWindow window, click Open.

6. In the Open dialog box, move to the E:\Labfiles\Lab 5\Ex2\Starter folder, click Commands.txt, and then click Open.

7. In the MainWindow window, verify that the text in the following code example is displayed in the editor TextBox control.

```
Move x, 10
Move y, 20
If x &lt;t; y Add x, y
If x &gt;gt; y &amp;amp; x &lt;lt; 20 Sub x, y
Store 30
```

This is the text from the Commands.txt file. Notice that the <, >, and & characters have been replaced with the text &lt;, &gt;, and &amp;.

8. Close the MainWindow window and return to Visual Studio.