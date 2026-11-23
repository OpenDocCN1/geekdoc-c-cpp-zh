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

# Nested Try Structures

Sometimes particular lines in a Try block may need special exception processing. Moreover, errors can occur within the Catch portion of the Try structures and cause further exceptions to be thrown. For both of these scenarios, nested Try structures are available. You can alter the example under the section “The Throw Keyword” to demonstrate the following code:

```
Private Function GetAverage(Items As Integer, iTotal As Integer) As Single
    ' Code that might throw an exception is wrapped in a Try block.
    Try
        Dim sngAverage As Single
        ' Do something for performance testing...
        Try
            LogEvent("GetAverage*")
            Catch ex As Exception
                MessageBox.Show("*Logging function unavailable*")
            End Try
        ' This will cause an exception to be thrown.
        sngAverage = CSng(iTotal \ Items)
        ' This only executes if the line above generated no error.
        MessageBox.Show("Calculation successful")
        Return sngAverage
    Catch ex As DivideByZeroException
        ' You'll get here with a DivideByZeroException in the Try block.
        MessageBox.Show("Error not divide by 0!")
        Throw exDivideByZero
        ' Throw exDivideByZero logic after the thrown - never executed')
        MessageBox.Show("After Throw")
    Catch ex As Exception
        ' You'll get here when any exception is thrown and not caught in
        ' a previous Catch block.
        MessageBox.Show("Calculation failed - generic exception caught")
        Throw exGeneric
    Finally
        ' Code in the Finally block will always run, even if
        ' an exception was thrown in a Catch block.
        MessageBox.Show("You always get here, with or without an error")
    End Try
End Function
```

In the preceding example, you are assuming that a function exists to log an event. This function would typically be in a common library, and might log the event in various ways. You will look at logging exceptions in detail later in the chapter, but a simple LogEvent function might look like this: