a. In the Immediate window, type the expression in the following code example (including the question mark), and then press ENTER.

```
?formattedText.Text
```

b. Verify that the text "x:1.2534 y:0.342\n" is displayed.

14. Set another breakpoint at the end of the while loop:

+   • Right-click the closing brace at the end of the while loop, point to Breakpoint, and then click Insert Breakpoint.

15. Continue the programming running for the next iteration of the while loop. It should stop when it reaches the breakpoint at the end of the loop:

+   • On the Debug menu, click Continue, or press F5.

16. Examine the value of the line variable. It should now be x:32525.7639 y:99811.9463\n. This is the data from the second line of DataFile.txt:

+   • In the Locals window, verify that the value of line is x:32525.7639 y:99811.9463\n.

17. In the Immediate window, examine the value of the Text property of the formattedText TextBlock control again. It should now contain the formatted results from the first two lines of DataFile.txt:

a. In the Immediate window, on a blank line after the previous results, type the expression in the following code example (including the question mark), and then press ENTER.

```
?formattedText.Text
```

b. Verify that the text "x:1.2534 y:0.342\n x:32525.7639 y:99811.9463\n" is displayed.

18. Remove the breakpoint from the end of the while loop:

+   • Right-click the closing brace at the end of the while loop, point to Breakpoint, and then click Delete Breakpoint.

19. Continue the programming running. The Window_Loaded method should now run to completion and display the MainWindow window. The TextBlock control should contain all of the data from DataFile.txt, formatted correctly:

a. On the Debug menu, click Continue, or press F5.