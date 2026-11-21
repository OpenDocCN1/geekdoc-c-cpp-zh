# The ASP.NET Web Site Administration Tool

![](bbox=[0.15, 0.11, 0.77, 0.38])

# Constructors and methods of the SmtpClient class

| Constructor | Description |
|---|---|
| SmtpClient() | Creates a client using the settings specified in the web.config file. |
| SmtpClient(name) | Creates a client that can send email to the specified SMTP server. |
| SmtpClient(name, port) | Creates a client that can send email to the specified SMTP server and port. |
| Method | Description |
| Send(message) | Sends the specified MailMessage object. |
| Send(from, to, subject, body) | Creates and sends an email message using the specified from, to, subject, and body strings. |

# Code that sends a message using settings in the web.config file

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

+   - To send an email message, you use the SmtpClient class in the System.Net.Mail namespace.
+   - To use the Web Site Administration Tool to specify the settings that will be used to send email messages, select the WEBSITE->ASP.NET Configuration command, display the Application tab, click the Configure SMTP E-mail Settings link, and enter the values.

Figure 20-4 How to send an email message