```
Dim account = CloudStorageAccount.FromConfigurationSetting("DataConnectionString")
' retrieve a reference to the messages queue
Dim client As CloudQueueClient = account.CreateCloudQueueClient()
Dim queue = client.GetQueueReference("emailqueue")
While (True)
    Thread.Sleep(10000)
    If queue.Exists() Then
        Dim msg = queue.GetMessage()
        If (msg IsNot Nothing) Then
            Dim body As String = msg.AsString
            Trace.TraceInformation(String.Format("Message '{0}' processed.",
            msg.AsString))
            queue.DeleteMessage(msg)
        End If
    End If
End While
End Sub
```

Code snippet from CloudToDoWithQueue

Just as you did on the client side, the first steps are to retrieve the account, and then retrieve an instance of CloudQueueClient and use that to open the queue. You call GetMessage to retrieve any message added, process the message, and call DeleteMessage to prevent it from being processed again. Recall that after you call GetMessage, the message will be invisible to other workers for 30 seconds, so your processing should take less than that amount of time or you might end up with multiple results.

You can hard-code your settings for the actual e-mail but a better solution is to load them from a secure location, such as the project’s settings. Right-click the EmailWorker project and open the Properties dialog. On the Settings tab, add the following properties:

| PROPERTY | TYPE | DESCRIPTION |
|---|---|---|
| SmtpServer | String | The IP address or hostname of your SMTP server. You should be able to get this from your e-mail administrator or service. |
| SmtpPort | Integer | The port on the SMTP server that provides SMTP access. This may be 25 if the server is not set to use security, or another port if secure. Again, contact your administrator if you have questions. |
| UserID | String | The user account on the SMTP server (if you need to log in) |
| Password | String | The password for the user account on the SMTP server (if you need to log in) |
| Recipient | String | The e-mail address that will receive the message. Set this to your e-mail account to receive the notification message. |

The EmailMessage method uses these settings to send the message using the SmtpClient class in the System.Net.Mail namespace:

```
Private Sub EmailMessage(ByVal message As CloudQueueMessage)
    ' create email
    Dim msg As New Mail.MailMessage
    With msg
        .Subject = "Task completion notification"
        .To.Add(msg.Settings("Recipient").ToString)
        .Body = message.AsString
        .From = New Mail.MailAddress(My.Settings("UserID").ToString)
    End With
    Dim userId As String = My.Settings("UserID").ToString
    Dim pwd As String = My.Settings("Password").ToString
```