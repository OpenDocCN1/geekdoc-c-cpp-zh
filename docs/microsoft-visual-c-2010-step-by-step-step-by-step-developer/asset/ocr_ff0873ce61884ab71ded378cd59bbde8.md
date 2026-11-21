+   3. Type 9876543 in the left operand text box, type 9876543 in the right operand text box, click the Multiplication button, and then click Calculate.

The value –1195595903 appears in the Result text box on the form. This is a negative value, which cannot possibly be correct. This value is the result of a multiplication operation that silently overflowed the 32-bit limit of the int type.

+   4. Click Quit, and return to the Visual Studio 2010 programming environment.

+   5. In the Code and Text Editor window displaying Window1.xaml.cs, locate the multiplyValues method. It looks like this:

```
private int multiplyValues(int leftHandSide, int rightHandSide)
{
    expression Text = leftHandSide.ToString() + " * " + rightHandSide.ToString();
    return leftHandSide * rightHandSide;
}
```

The return statement contains the multiplication operation that is silently overflowing.

+   6. Edit the return statement so that the return value is checked, like this:

```
return checked(leftHandSide * rightHandSide);
```

The multiplication is now checked and will throw an OverflowException rather than silently returning the wrong answer.

+   7. Locate the calculateClick method.

+   8. Add the following catch handler immediately after the existing FormatException catch handler in the calculateClick method:

```
catch (OverflowException oEx)
{
    result.Text = oEx.Message;
}
```

Tip The logic of this catch handler is the same as that for the FormatException catch handler. However, it is still worth keeping these handlers separate rather than simply writing a generic Exception catch handler because you might decide to handle these exceptions differently in the future.

+   9. On the Debug menu, click Start Without Debugging to build and run the application.

+   10. Type 9876543 in the left operand text box, type 9876543 in the right operand text box, click the Multiplication button, and then click Calculate.

The second catch handler successfully catches the OverflowException and displays the message “Arithmetic operation resulted in an overflow” in the Result text box.

+   11. Click Quit to return to the Visual Studio 2010 programming environment.