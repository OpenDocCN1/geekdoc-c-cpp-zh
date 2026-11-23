The call objC.GetBaseException will trace back though the InnerException, for ObjC, which is objB, and then through objB's InnerException, which is the original exception, objA. However, objA has a null InnerException because it's an original exception caused by the divide by zero. Thus, objC.GetBaseException.Message returns the Message property of the original OverflowException message even though you've thrown multiple messages since the original error occurred: Messagebox.Show(objC.GetBaseException.Message)

To put it another way, the code traverses back to the exception caught as objA and displays the same message as the objA.Message property would, as shown in Figure 6-5.

![](bbox=[0.75, 0.19, 0.92, 0.305])

FIGURE 6-5

# HelpLink

The HelpLink property gets or sets the help link for a specific Exception object. It can be set to any string value, but it's typically set to a URL. If you create your own exception in code, you might want to set HelpLink to a URL (or a URN) describing the error in more detail. Then the code that catches the exception can go to that link. You could create and throw your own custom application exception with code like the following:

```
Dim exc As New ApplicationException("A short description of the problem")
exc.HelpLink = "http://mysite.com/somehtmlfile.htm"
Throw exc
```

Code snippet from ExceptionHandlingSampleCodeForm

When trapping an exception, the HelpLink can be used to launch a viewer so the user can see details about the problem. The following example shows this in action, using the built-in Explorer in Windows:

```
Sub HandlerExample4()
    Try
        Dim exc As New ApplicationException("A short description of the problem")
        exc.HelpLink = "http://mysite.com/somehtmlfile.htm"
        Throw exc
    ' Catch the error.
    Catch exc As System.Exception
        Shell("explorer.exe " & exc.HelpLink)
    End Try
End Sub
```

Code snippet from ExceptionHandlingSampleCodeForm

This results in launching Internet Explorer to show the page specified by the URL. Most exceptions thrown by the CLR or the .NET Framework's classes have a blank HelpLink property. You should only count on using HelpLink if you have previously set it to a URL (or some other type of link information) yourself.

# INTEROPERABILITY WITH VB6-STYLE ERROR HANDLING

Because Visual Basic 2010 still supports the older On Error statement from pre-.NET versions of VB, you may encounter code that handles errors with On Error instead of with structured exception handling. You can use both techniques in a single program, but it is not possible to use both in a single routine. If you attempt to use both On Error and Try...Catch in a single routine, you will get a syntax error.

The Visual Basic compiler does allow the two techniques for handling errors to communicate with each other. For example, suppose you have a routine that uses Err.Raise to promote the error to the calling code. Also suppose that the calling code makes the call in a Try...Catch block. In that case, the error created by Err.Raise becomes an exception in the calling code and is trapped by a Catch block just as a