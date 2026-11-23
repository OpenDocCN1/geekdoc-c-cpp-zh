processing. Although the call in response to the button click comes off the main application thread, the one from inside ReceiveThreadEntryPoint does not. Here is what the delegate looks like:

```
Public Class ConversationForm
    ' members...
    Private _clientUsername As String = "Foo"
    Private _client As TcpClient
    Private _stream As NetworkStream
    Private _direction As ConversationDirection
    Private _receiveThread As Thread
    Private _transmitThread As Thread
    Private _transmitQueue As New Queue()
    Private _readerWriterLock As New ReaderWriterLock()
    Public Delegate Sub ShowMessageDelegate(ByVal message As Message)
```

Here is the method implementation:

```
Public Sub ShowMessage(ByVal message As Message)
    ' Thread?
    If ConnectForm.IsMainThread() = False Then
        Dim args() As Object
        args(0) = message
        Invoke(New ShowMessageDelegate(AddressOf ShowMessage), args)
        Return...
    End If
    If ...
    AllMessagesField.Text &= message.ToString()
End Sub
```

All that remains now is to spin up the threads. This should be done from within ConfigureClient. Before the threads are spun up, you need to obtain the stream and store it in the private _stream field. After that, you create new Thread objects as normal:

```
Public Sub ConfigureClient(ByVal client As TcpClient, _
    ByVal direction As ConversationDirection)
    ' Set it
    _client = client
    _direction = direction
    ' Update the window...
    UpdateCaption()...
    Get the stream...
    _stream = client.GetStream()
    ' Spin up the threads...
    _transmitThread = New Thread(AddressOf TransmitThreadEntryPoint)
    _transmitThread.Start()
    _receiveThread = New Thread(AddressOf ReceiveThreadEntryPoint)
    _receiveThread.Start()
End Sub
```

At this point, you should be able to connect and exchange messages, as shown in Figure 29-7.