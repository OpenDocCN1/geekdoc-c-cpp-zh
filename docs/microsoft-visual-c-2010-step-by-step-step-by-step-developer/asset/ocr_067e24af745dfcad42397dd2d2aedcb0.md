11. Add a catch block immediately after the closing brace for this new try block, as follows:

```
catch (FormatException fEx)
{
    result.Text = fEx.Message;
}
```

This catch handler catches the FormatException thrown by int.Parse and then displays in the result text box at the bottom of the form the text in the exception's Message property.

12. On the Debug menu, click Start Without Debugging.

13. Type John in the left operand text box, and then click Calculate.

The catch handler successfully catches the FormatException, and the message “Input string was not in a correct format.” is written to the Result text box. The application is now a bit more robust.

![](bbox=[0.22, 0.37, 0.56, 0.64])

14. Replace John with the number 10, type Sharp in the right operand text box, and then click Calculate.

The try block surrounds the statements that parse both text boxes, so the same exception handler handles user input errors in both text boxes.

15. Replace Sharp with 20 in the right operand text box, click the Addition button, and then click Calculate.

The application works as expected and displays the value 30 in the Result text box.

16. Click Quit to return to the Visual Studio 2010 programming environment.