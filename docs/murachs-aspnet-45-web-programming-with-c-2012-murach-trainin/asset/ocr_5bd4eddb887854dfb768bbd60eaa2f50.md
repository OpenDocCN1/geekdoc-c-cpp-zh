# Constructors and properties of the MailMessage class

| Constructor | Description |
| :--- | :--- |
| `MailMessage()` | Creates an empty mail message. |
| `MailMessage(from, to)` | Creates a mail message with the to and from addresses specified as strings or MailAddress objects. |
| `MailMessage(from, to, subject, body)` | Creates a mail message with the to address, from address, subject and body specified as strings. |
| Property | Description |
| From | A MailAddress object for the message sender. |
| To | A collection of MailAddress objects for the message recipients. |
| Cc | A collection of MailAddress objects for the copy recipients. |
| Bcc | A collection of MailAddress objects for the blind copy recipients. |
| Subject | The subject line for the message. |
| Body | The body of the message. |
| IsBodyHtml | A Boolean value that indicates if the body of the message contains HTML. The default is False. |
| Attachments | A collection of Attachment objects. |
| AlternateViews | A collection of AlternateView objects for multipart emails. |

# Constructors of the MailAddress class

| Constructor | Description |
| :--- | :--- |
| `MailAddress(address)` | Creates an email address with the specified address string. |
| `MailAddress(address, displayName)` | Creates an email address with the specified address and display strings. |

# Code that creates an email message with a carbon copy

```
```csharp
private void SendTextMessageCC(string fromName,
string fromAddress, string toAddress, string subject, string body, string ccAddress)
{
    MailAddress fromAdd = new MailAddress(fromAddress, fromName);
    MailAddress toAdd = new MailAddress(toAddress);
    MailAddress ccAdd = new MailAddress(ccAddress);
    MailMessage msg = new MailMessage(fromAdd, toAdd);
    msg.Subject = subject;
    msg.Body = body;
    msg.CC.Add(ccAdd);
}
```
```

# Another way to create a message

```
```csharp
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
msg.CC.Add(new MailAddress(ccAddress));
```
```

Figure 20-3 How to create an email message