```
Public Sub New(ByVal name As String, ByVal message As String)
    username = name
    _message = message
End Sub
Public Overrides Function ToString() As String
    Dim builder As New StringBuilder(username)
    builder.Append(" says:")
    builder.Append(ControlChars.CrLf)
    builder.Append(message)
    builder.Append(ControlChars.CrLf)
    Return builder.ToString()
End Function
End Class
```

Code snippet from WroxMessenger

Now all you have to do is spin up two threads: one for transmission and one for reception, updating the display. You need two threads per conversation, so if you have 10 conversations open, you need 20 threads plus the main UI thread, plus the thread running TcpListener.

Receiving messages is complex. When calling Deserialize on BinaryFormatter, you give it the stream returned to you from TcpClient. If there is no data, then this blocks. If there is data, then it is decoded into a Message object that you can display. If you have multiple messages coming down the pipe, then BinaryFormatter keeps processing them until the pipe is empty. Here is the method for which should be added to ConversationForm. Remember that you haven't implemented ShowMessage yet:

```
Protected Sub ReceiveThreadEntryPoint()
    ' Create a formatter...
    Dim formatter As New BinaryFormatter()
    ' Loop
    Do While True
        Receive...
        Dim message As Message = formatter.Deserialize(_stream)
        If message Is Nothing Then
            Exit Do
        End If
        ' Show it...
        ShowMessage(message)
    Loop
End Sub
```

Code snippet from WroxMessenger

Transmitting messages is a bit more complex. You want a queue (managed by a System.Collections .Queue) of outgoing messages. Every second, you will examine the state of the queue. If you find any messages, then you use BinaryFormatter to transmit them. Because you will be accessing this queue from multiple threads, you use a System.Threading.ReaderWriterLock to control access. To minimize the amount of time you spend inside locked code, you quickly transfer the contents of the shared queue into a private queue that you can process at your leisure. This enables the client to continue to add messages to the queue through the UI, even though existing messages are being sent by the transmit thread.

First, add the following members to ConversationForm:

```
Public Class ConversationForm
    Private _username As String = "Foo*"
    Private _client As TcpClient
    Private _networkStream As Stream
    Private _direction As ConversationDirection
    Private _receiveThread As Thread
    Private _transmitThread As Thread
```