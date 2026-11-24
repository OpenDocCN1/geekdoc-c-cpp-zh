+   * The cursor moves to the opening brace at the start of the body of the while loop.

+   6. Examine the value of the line variable. It should be 1.2543,0.342. This is the text from the first line of the DataFile.txt file. The Console.ReadLine statement in the while statement reads this text from the file:

+   * In the Locals window, verify that the value of line is 1.2543,0.342.

+   7. Step into the next statement:

+   * On the Debug menu, click Step Into, or press F11.

The cursor moves to the line in the following code example.

```
line = line.Replace(",", " y:");
```

+   8. Step into the next statement:

+   * On the Debug menu, click Step Into, or press F11.

+   9. Examine the value of the line variable. It should now be 1.2543 y:0.342. This is the result of calling the Replace method and assigning the result back to line:

+   * In the Locals window, verify that the value of line is 1.2543 y:0.342.

+   10. Step into the next statement:

+   * On the Debug menu, click Step Into, or press F11.

+   11. Examine the value of the line variable. It should now be x:1.2543 y:0.342\n. This is the result of prefixing the text "x:" to line and suffixing a newline character:

+   * In the Locals window, verify that the value of line is x:1.2543 y:0.342\n.

+   12. Step into the next statement:

+   * On the Debug menu, click Step Into, or press F11.

The cursor moves to the closing brace at the end of the while loop.

+   13. In the Immediate window, examine the value of the Text property of the formattedText TextBlock control. It should contain the same text as the line variable:

Note: If the Immediate window is not visible, press CTRL+ALT+I.