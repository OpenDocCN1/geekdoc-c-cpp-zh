```
Dim message As Message = Nothing
Try
    message = formatter.Deserialize(_stream)
Catch
End Try

If message Is Nothing Then
    Exit Do
End If

' Show it...
ShowMessage(message)
Loop
End Sub
```

How do you deal with actually closing the socket? You tweak the Dispose method of the form itself (you can find this method in the Windows-generated code section of the file), and if you have a _socket object, you close it:

```
<System.Diagnostics.DebuggerNonUserCode()> _
Protected Overrides Sub Dispose(ByVal disposing As Boolean)
    Try
        If disposing AndAlso components IsNot Nothing Then
            components.Dispose()
        End If

        ' Close the socket...
        If Not _socket Is Nothing Then
            _socket.Close()
            _socket = Nothing
        End If
    Finally
        MyBase.Dispose(disposing)
    End Try
End Sub
```

Now you will be able to start a conversation; and if one of the windows is closed, then <disconnect> will appear in the other, as shown in Figure 29-8. In the background, the four threads (one transmit and one receive per window) will spin down properly.

The application itself still will not close properly, even if you close all the windows, because you need to stop the Listener when ConnectForm closes. To do so, make listener implement IDisposable:

```
Public Class Listener
    Implements IDisposable

    Public Sub Dispose() Implements System.IDisposable.Dispose
        ' Stop it...
        Finalize()
        SuppressFinalize(Me)
    End Sub

    Protected Overrides Sub Finalize()
        ' Stop the listener...
        If Not _listener Is Nothing Then
            _listener.Stop()
            _listener = Nothing
        End If

        ' Stop the thread...
        If Not _thread Is Nothing Then
```

![](bbox=[0.69, 0.53, 0.93, 0.89])