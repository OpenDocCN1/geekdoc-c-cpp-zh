
```
Catch excGeneric As Exception
    ' You'll get here when any exception is thrown and not caught in
    ' a previous Catch block.
    MessageBox.Show("Calculation failed - generic exception caught")
    Throw excGeneric
Finally
    ' Code in the Finally block will always run, even if
    ' an exception was thrown in a Catch block.
    MessageBox.Show("You always get here, with or without an error")
End Try
End Function
```

Code snippet from ExceptionHandlingSampleCodeForm

This code can be called from a button with similar code for calling GetAverage3. Just change the name of the function called to GetAverage4.

This technique is particularly well suited to dealing with problems detected in property procedures. Property Set logic often includes a check to ensure that the property is about to be assigned a valid value. If not, then throwing a new ArgumentException (instead of assigning the property value) is a good way to inform the calling code about the problem.

## The Exit Try Statement

The Exit Try statement will, under a given circumstance, break out of the Try or Catch block and continue at the Finally block. In the following example, you exit a Catch block if the value of items is 0, because you know that your error was caused by that problem:

```
Private Function GetAverage5(Items As Integer, total As Integer) As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' This will cause an exception to be thrown.
        sngAverage = CSng(total / Items)
        ' This only executes if the line above generated no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch excDivideByZero As DivideByZeroException
        ' You get here with an DivideByZeroException in the Try block.
        If Items = 0 Then
            Return 0
        End If
    Else
        MessageBox.Show("Error not caused by Items.")
    End If
    MessageBox.Show("More logic after the thrown - never executed")
    End Try
    Catch excGeneric As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw excGeneric
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

Code snippet from ExceptionHandlingSampleCodeForm

In your first Catch block, you have inserted an If block so that you can exit the block given a certain condition (in this case, if the overflow exception was caused because the value of Items was 0). The Exit Try goes immediately to the Finally block and completes the processing there:

```
If items = 0 Then
    Return 0
Exit Try
Else
    MessageBox.Show("Error not caused by Items")
End If
```

Now, if the overflow exception is caused by something other than division by zero, you'll get a message box displaying "Error not caused by items."

## Nested Try Structures

Sometimes particular lines in a Try block may need special exception processing. Moreover, errors can occur within the Catch portion of the Try structures and cause further exceptions to be thrown. For both of these scenarios, nested Try structures are available. You can alter the example under the section “The Throw Keyword” to demonstrate the following code:

```
Private Function GetAverage(Items As Integer, iTotal As Integer) As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' Do something for performance testing...
        Try
            LogEvent("GetAverage")
            Catch ex As Exception
                MessageBox.Show("Logging function unavailable")
            End Try
        ' This will cause an exception to be thrown.
        sngAverage = CSng(iTotal \ Items)
        ' This only executes if the line above generated no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch ex As DivideByZeroException
        ' You'll get here with a DivideByZeroException in the Try block.
        MessageBox.Show("Error not divide by 0!")
        Throw ex
        ' Throw ex logic after the thrown - never executed
        MessageBox.Show("After Throw")
    Catch ex As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw ex
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

In the preceding example, you are assuming that a function exists to log an event. This function would typically be in a common library, and might log the event in various ways. You will look at logging exceptions in detail later in the chapter, but a simple LogEvent function might look like this:

```
Public Sub LogEvent(ByVal sEvent As String)
    FileOpen(1, "logfile.txt", OpenMode.Append)
    PrintLine(1, DateTime.Now & " -- " & sEvent & vbCrLf)
    FileClose(1)
End Sub
```

Code snippet from ExceptionHandlingSampleCodeForm

In this case, you don't want a problem logging an event, such as a “disk full” error, to crash the routine. The code for the GetAverage6 function triggers a message box to indicate trouble with the logging function.

A Catch block can be empty. In that case, the exception is ignored. However, execution does not pick up with the line after the line that generated the error, but instead picks up with either the Finally block or the line after the End Try if no Finally block exists.

## Using Exception Properties

The previous examples have displayed hard-coded messages in message boxes, which is obviously not a good technique for production applications. Instead, a message box or log entry describing an exception should provide as much information as possible concerning the problem. To do this, various properties of the exception can be used.

The most brutal way to get information about an exception is to use the ToString method of the exception. Suppose that you modify the earlier example of GetAverage2 to change the displayed information about the exception like this:

```
Private Function GetAverage2(ByVal iItems As Integer, ByVal iTotal As Integer) _
    As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' This will cause an exception to be thrown.
        sngAverage = CSng(iTotal \ iItems)
        ' This only executes if the line above generates no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch excDivideByZero As DivideByZeroException
        ' You'll get here with a DivideByZeroException in the Try block.
        MessageBox.Show(excDivideByZero.ToString)
        Throw excDivideByZero
    Catch excGeneric As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw excGeneric
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

Code snippet from ExceptionHandlingSampleCodeForm

When the function is accessed with iItems = 0, a message box similar to the one in Figure 6-1 will be displayed.

## The Message Property

The message shown in Figure 6-1 is helpful to a developer because it contains a lot of information, but it's not something you would typically want users to see. Instead, a user normally needs to see a short description of the problem, and that is supplied by the Message property.

If the previous code is changed so that the Message property is used instead of ToString, then the message box will provide something like what is shown in Figure 6-2.

![](img/855329d412afe94041d9d66af91073f1_319_0.png)

![](img/855329d412afe94041d9d66af91073f1_319_1.png)

## The InnerException and TargetSite Properties

The InnerException property is used to store an exception trail. This comes in handy when multiple exceptions occur. It's quite common for an exception to occur that sets up circumstances whereby further exceptions are raised. As exceptions occur in a sequence, you can choose to stack them for later reference by use of the InnerException property of your Exception object. As each exception joins the stack, the previous Exception object becomes the inner exception in the stack.

For simplicity, you'll start a new code sample, with just a subroutine that generates your own exception. You'll include code to add a reference to an InnerException object to the exception you are generating with the Throw method.

This example also includes a message box to show what's stored in the exception's TargetSite property. As shown in the results, TargetSite will contain the name of the routine generating the exception — in this case, HandlerExample. Here's the code:

```
Sub HandlerExample()
    Dim intX As Integer
    Dim intY As Integer
    Dim intZ As Integer
    intX = 0
    intY = 5
    ' First Required Error Statement.
    Try
        ' Cause a divide by zero.
        intZ = CType(intX / intY, Integer)
    ' Catch the error.
    Catch objJA As System.DivideByZeroException
        Try
            Throw (New Exception("0 as divisor", objJA))
        Catch objJB As Exception
            Dim strErr As String
            strErr = "My Message: " & objJB.Message & vbCrLf & vbCrLf
            strErr &= "Inner Exception Message: " & _
                objJB.InnerException.Message & vbCrLf & vbCrLf
            strErr &= "Method Error Occurred: " & objJB.TargetSite.Name
            MessageBox.Show(strErr)
        End Try
    End Try
End Sub
```
