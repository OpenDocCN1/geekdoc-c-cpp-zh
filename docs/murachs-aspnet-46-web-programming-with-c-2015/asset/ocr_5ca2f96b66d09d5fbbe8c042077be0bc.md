# Constructors and methods of the SmtpClient class

| Constructor | Description |
| :--- | :--- |
| `SmtpClient()` | Creates a client using the settings specified in the Web.config file. |
| `SmtpClient(name)` | Creates a client that can send email to the specified SMTP server. |
| `SmtpClient(name, port)` | Creates a client that can send email to the specified SMTP server and port. |
| Method | Description |
| `Send(message)` | Sends the specified MailMessage object. |
| `Send(from, to, subject, body)` | Creates and sends an email message using the specified from, to, subject, and body strings. |

# SMTP configuration settings in a Web.config file

```
<configuration>
.
.
<system.net>
<mailSettings>
<smtp from="murachbooks@murach.com">
<network host="localhost" port="25" />
</smtp>
</mailSettings>
</system.net>
.
.
</configuration>
```

# Code that sends a message using settings in the Web.config file

```
SmtpClient client = new SmtpClient();
client.Send(msg);
```

# Code that creates and sends a message to a named server

```
SmtpClient client = new SmtpClient("localhost");
client.Send(fromAddress, toAddress, subject, body);
```

# Description

+   * To send an email message, you use the SmtpClient class in the System.Net.Mail namespace.
+   * You can store the SMTP configuration settings that the SmtpClient class needs in the application's Web.config file, or you can specify these settings when you create an instance of the SmtpClient class.