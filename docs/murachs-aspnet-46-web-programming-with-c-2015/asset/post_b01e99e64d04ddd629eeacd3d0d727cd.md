
## How to use a third-party SMTP server

Out of the box, your ASP.NET applications won’t be able to send email.
This is true whether you’re using IIS Express or the full version of IIS to host
your applications. As a result, before you can test an ASP.NET application that
sends email messages, you must install an SMTP server.

In previous versions of Windows, you could use the SMTP server that was
built into IIS. Now, though, IIS doesn’t include an SMTP server, so you’ll need
to get a separate one. Several SMTP servers can be downloaded for free from
the Internet. One of these is called Papercut, and it’s hosted on the Codeplex
website. This SMTP server is designed for development environments.

Figure 21-2 describes how to download and use Papercut. It’s a dummy
SMTP server that works by intercepting emails sent from your application and
displaying them in an inbox-like interface. No emails get sent, however, which
means that you can send emails to and from any email address without worrying
about cluttering up an actual inbox.

Once an email message is in the Papercut “inbox”, you can use the options
above the email message to view it. The Message option shows you how the
email will look in an inbox as shown here. The Headers option shows you the
email’s headers, the Body option shows you the body of the email, and the
Sections option lists the sections that make up an email. That includes the text
and HTML in a multipart message, which you’ll learn about shortly. Finally, the
Raw option shows you the entire message, including headers, html, CSS, and
anything else that’s in the email.

When you close or minimize the user interface, it will be minimized to the
system tray. This means that it will still be running, and when your application
sends an email, you will get a notification in the lower right corner of your
screen, as shown here. This is similar to the way that many mail clients work.
Clicking on the notification will open the Papercut interface.

If you want to completely exit the Papercut application, you can click on
the Exit button near the right side of the toolbar. You can also use the technique
described in this figure to change the default behavior so the application exits on
close rather than minimizing on close.

If you exit from Papercut completely, you should know that the code that
sends the email will fail and the application will throw an exception. It’s a good
idea to do this during testing, though, so you can be sure that your application
handles the exception appropriately.

## The third-party Papercut SMTP server application interface

![](img/5cb033197cf93d63092d2de16fc45438_780_0.png)

## An email notification when Papercut is minimized in the system tray

![](img/5cb033197cf93d63092d2de16fc45438_780_1.png)

## How to install and work with Papercut

- At http://papercut.codeplex.com, click on Downloads and choose the ClickOnce Installer. Save the Papercut.application file to your downloads folder.
- Double-click the Papercut.application file and then click Install. When the installation is done, the interface will open with the Welcome to Papercut email shown above.
- When you click the close button at the right side of the toolbar, the Papercut application is minimized to the system tray. To display the application again, click on an email notification like the one shown above. Or, click the up arrow in the lower right corner of the task bar and then click on the Papercut icon.
- To completely exit Papercut, click the Exit button in the toolbar. If you’d like Papercut to exit on close, click on the Options button and uncheck the Minimize on Close check box.
- To open Papercut again, find the Papercut folder in the Start menu and click on the Papercut icon. This folder also has a link to the Codeplex website, which hosts Papercut.

## Description

- Previous versions of Windows included an SMTP server with IIS, but now you must download a separate SMTP server even if you have the full version of IIS installed.

## How to create an email message

Figure 21-3 shows the constructors and properties of the MailMessage class that you use to create email messages. It also shows the constructors of the MailAddress class. This class is used to create the addresses that are stored in the From, To, CC, and Bcc properties of a mail message. These classes are part of the System.Net.Mail namespace.

The first example in this figure illustrates how you can use these classes to create a mail message that includes a carbon copy (cc). Here, all of the values needed to create the email message are passed to the method as arguments. Then, the first three statements of the method create MailAddress objects for the from, to, and cc addresses. Notice that the MailAddress object for the from address includes both an email address and a display name. When a display name is included, it’s displayed in the mail client’s email list instead of the email address.

The fourth statement in this method creates a MailMessage object using the to and from MailAddress objects. Then, the next two statements set the Subject and Body properties of the message. Finally, the last statement adds the cc MailAddress object to the collection of objects in the CC property.

The second example in this figure shows how to create the same email as in the first example without setting the display name for the sender. To do that, you create the MailMessage object using the from and to addresses and the subject and body. This example also illustrates how you can create a MailAddress object for the carbon copy and add it to the collection of objects using a single statement.

Although the examples in this figure create messages that will be sent to a single recipient, you should realize that you can send a message to any number of recipients. To do that, you need to use the first constructor for the MailMessage class shown here to create an empty mail message. Then, you can create a MailAddress object for the sender and assign it to the From property of the message. And you can create a MailAddress object for each recipient and add it to the collection of MailAddress objects returned by the To property of the mail message. For example, to create a message that will be sent to two people, your code will look something like this:

```
MailMessage msg = new MailMessage();
msg.From = new MailAddress("anne@murach.com");
msg.To.Add(new MailAddress("mike@murach.com"));
msg.To.Add(new MailAddress("maryd@techknowsolve.com"));
```

## Constructors and properties of the MailMessage class

| Constructor | Description |
| :--- | :--- |
| `MailMessage()` | Creates an empty mail message. |
| `MailMessage(from, to)` | Creates a mail message with the to and from addresses specified as strings or MailAddress objects. |
| `MailMessage(from, to, subject, body)` | Creates a mail message with the to address, from address, subject, and body specified as strings. |
| Property | Description |
| From | A MailAddress object for the message sender. |
| To | A collection of MailAddress objects for the message recipients. |
| CC | A collection of MailAddress objects for the copy recipients. |
| Bcc | A collection of MailAddress objects for the blind copy recipients. |
| Subject | The subject line for the message. |
| Body | The body of the message. |
| IsBodyHtml | A Boolean value that indicates if the body of the message contains HTML. The default is False. |
| Attachments | A collection of Attachment objects. |
| AlternateViews | A collection of AlternateView objects for multipart emails. |

## Constructors of the MailAddress class

| Constructor | Description |
| :--- | :--- |
| `MailAddress(address)` | Creates an email address with the specified address string. |
| `MailAddress(address, displayName)` | Creates an email address with the specified address and display strings. |

## Code that creates an email message with a carbon copy

```
private void SendTextMessageCC(string fromAddress, string fromName,
    string toAddress, string subject, string body, string ccAddress)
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

## Another way to create a message

```
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
msg.CC.Add(new MailAddress(ccAddress));
```
