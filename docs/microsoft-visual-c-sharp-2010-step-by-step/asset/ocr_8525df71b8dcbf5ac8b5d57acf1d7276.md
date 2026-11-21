list box, select MathsOperators – Microsoft Visual Studio: Visual Studio 2010 and then click Yes:

![](bbox=[0.19, 0.12, 0.54, 0.42])

+   6. If you are using Visual C# 2010 Express, click Close Program. On the Debug menu, click Start Debugging. Type John in the left operand text box, and then click Calculate.

+   7. Visual Studio 2010 displays your code and highlights the statement that caused the exception together with a dialog box that describes the exception. In this case, it is “Input string was not in a correct format.” You can see that the exception was thrown by the call to int.Parse inside the calculateClick method. The problem is that this method is unable to parse the text “John” into a valid number.

> > **Note** You can view the code that caused an exception only if you actually have the source code available on your computer.

+   8. In the Debug toolbar, click the Stop Debugging button. The program terminates.

+   9. Display the code for the file Window1.xaml.cs in the Code and Text Editor window, and locate the calculateClick method.

+   10. Add a try block (including braces) around the four statements inside this method, as shown in bold type here:

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculate(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
```