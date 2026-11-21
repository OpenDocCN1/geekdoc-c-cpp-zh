Windows detects that your application has thrown an exception, and an exception dialog box appears (eventually). The application has thrown an exception, but your code does not catch it yet.

+   9. Click Close program.

The application terminates, and you return to Visual Studio 2010.

Now that you have written a throw statement and verified that it throws an exception, you will write a catch handler to handle this exception.

# Catch the exception

+   1. In the Code and Text Editor window displaying Window1.xaml.cs, locate the calculateClick method.

+   2. Add the following catch handler immediately below the existing two catch handlers in the calculateClick method:

```
catch (InvalidOperationException ioEx)
{
    result.Text = ioEx.Message;
}
```

This code catches the InvalidOperationException that is thrown when no operator button is selected.

+   3. On the Debug menu, click Start Without Debugging.

+   4. Type 24 in the left operand text box, type 36 in the right operand text box, and then click Calculate.

The message “No operator selected” appears in the Result text box.

+   5. Click Quit.

The application is now a lot more robust than it was. However, several exceptions could still arise that are not caught and that will cause the application to fail. For example, if you attempt to divide by 0, an unhandled DivideByZeroException will be thrown. (Integer division by 0 does throw an exception, unlike floating-point division by 0.) One way to solve this is to write an ever larger number of catch handlers inside the calculateClick method. However, a better solution is to add a general catch handler that catches Exception at the end of the list of catch handlers. This will trap all unhandled exceptions.

> Tip The decision of whether to catch all unhandled exceptions explicitly in a method depends on the nature of the application you are building. In some cases, it makes sense to catch exceptions as close as possible to the point at which they occur. In other situations, it is more useful to let an exception propagate back to the method that invoked the routine that threw the exception and handle the error there.