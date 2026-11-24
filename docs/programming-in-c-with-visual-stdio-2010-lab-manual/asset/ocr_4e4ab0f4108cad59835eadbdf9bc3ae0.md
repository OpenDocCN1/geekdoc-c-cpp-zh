+   4. Examine the value of the `line` variable. It should be `null` because it has not yet been assigned a value.
+   
+   5. Step into the next statement.
+   
+      The cursor moves to the opening brace at the start of the body of the `while` loop.
+   
+   6. Examine the value of the `line` variable. It should be `1.2543 0.342`. This is the text from the first line of the DataFile.txt file. The `Console.ReadLine` statement in the `while` statement reads this text from the file.

+   7. Step into the next statement.
+   
+      The cursor moves to the line in the following code example.
+   
+      ```
+      line = line.Replace(",", " y:");
+      ```

+   8. Step into the next statement.
+   
+   9. Examine the value of the `line` variable. It should now be `1.2543 y:0.342`. This is the result of calling the `Replace` method and assigning the result back to `line`.
+   
+   10. Step into the next statement.
+   
+   11. Examine the value of the `line` variable. It should now be `x:1.2543 y:0.342\n`. This is the result of prefixing the text `x:` to `line` and suffixing a newline character.
+   
+   12. Step into the next statement.
+   
+      The cursor moves to the closing brace at the end of the `while` loop.
+   
+   13. In the Immediate window, examine the value of the `Text` property of the `formattedText TextBlock` control. It should contain the same text as the `line` variable.

> > **Note:** If the Immediate window is not visible, press CTRL+ALT+I.

+   14. Set another breakpoint at the end of the `while` loop.
+   
+   15. Continue the programming running for the next iteration of the `while` loop. It should stop when it reaches the breakpoint at the end of the loop.