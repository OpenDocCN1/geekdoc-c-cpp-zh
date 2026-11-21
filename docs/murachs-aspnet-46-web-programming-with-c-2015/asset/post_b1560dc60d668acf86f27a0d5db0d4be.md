
## How to send an email message

After you create an email message, you send it using the SmtpClient class shown in the table in figure 21-4. The technique you use to do that depends on the message you're sending and whether you have set the SMTP configuration settings for the application.

To set the SMTP configuration settings, you add code like that shown in the first example in this figure to the application's Web.config file. Here, the smtp element specifies the from address for the email. Then, the network element specifies the name of the host server and the port number to be used. It's important to note that the server name shown here, localhost, doesn't necessarily refer to IIS. Instead, it refers to the SMTP server that's installed on your local machine.

The second example in this figure shows how to send a message using settings in the Web.config file. When you use this technique, you don't have to specify the name or port for the SMTP server when you create the SmtpClient object. Instead, these settings are taken from the smtp element of the Web.config file.

The second example also illustrates how to send a message that's been stored in a MailMessage object. To do that, you simply name the MailMessage object on the Send method.

If you haven't set the SMTP configuration options, or if you want to override these options, you can specify the domain name of the server when you create the SmtpClient object. This is illustrated in the third example in this figure. Here, the name "localhost" is specified so the SMTP server on the local machine will be used. Notice that when you use the local server, you don't have to specify a port number. That's because the default port number is 25, which is also the default port for an SMTP server. If you use a server at a different port, though, you have to specify the port number.

The third example also illustrates how you can send a mail message without creating a MailMessage object. To do that, you just pass the from and to addresses and the subject and body text to the Send method. Then, the Send method creates the MailMessage object for you and sends it. You can use this format of the Send method if the message is in simple text format, you don't need to send the message to more than one person, you don't need to send copies of the message to anyone, and you don't need to send attachments with the message.

## Constructors and methods of the SmtpClient class

| Constructor | Description |
| :--- | :--- |
| `SmtpClient()` | Creates a client using the settings specified in the Web.config file. |
| `SmtpClient(name)` | Creates a client that can send email to the specified SMTP server. |
| `SmtpClient(name, port)` | Creates a client that can send email to the specified SMTP server and port. |
| Method | Description |
| `Send(message)` | Sends the specified MailMessage object. |
| `Send(from, to, subject, body)` | Creates and sends an email message using the specified from, to, subject, and body strings. |

## SMTP configuration settings in a Web.config file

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

## Code that sends a message using settings in the Web.config file

```
SmtpClient client = new SmtpClient();
client.Send(msg);
```

## Code that creates and sends a message to a named server

```
SmtpClient client = new SmtpClient("localhost");
client.Send(fromAddress, toAddress, subject, body);
```

## Description

- To send an email message, you use the SmtpClient class in the System.Net.Mail namespace.
- You can store the SMTP configuration settings that the SmtpClient class needs in the application's Web.config file, or you can specify these settings when you create an instance of the SmtpClient class.

## How to add an attachment to an email message

An attachment is a file that's sent along with an email message. The most common types of attachments are text files, word processing documents, spreadsheets, photos, and other media files such as sound and video files.

Figure 21-5 shows how you can create an attachment and add it to an email message. After you create an attachment object using the Attachment class, you add the object to the mail message's Attachments collection. Then, you can send the message.

Note that the code examples in this figure use the MapPath method of the HttpServerUtility object to get the file path of the document to attach. This is a good way to get file paths because it means you won't have to adjust this code when you move from a development to a production server and the file paths change.

Since SMTP protocol is designed to send text messages, not binary files, any email attachment for a binary file must be converted to text format before it can be sent. Then, the text attachment must be converted back to a binary file when it's received. Fortunately, ASP.NET handles this conversion for you.

## The syntax for creating an attachment

```
new Attachment(fileName)
```

## One way to create a new attachment and add it to a message

```
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
string fileName = Server.MapPath("Attachments/ReturnPolicy.docx");
Attachment attach = new Attachment(fileName);
msg.Attachments.Add(attach);
```

## Another way to create a new attachment and add it to a message

```
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
string fileName = Server.MapPath("Attachments/ReturnPolicy.docx");
msg.Attachments.Add(new Attachment(fileName));
```

## Description

- An attachment is a file that is sent along with an email message. When the recipient receives the email message, they can open or save the attachment.
- To add an attachment to an email message, you create the attachment using the Attachment class. Then, you add the attachment to the message using the Add method of the Attachments collection of the MailMessage class.
- If an email attachment contains a binary file, it must be converted to text before it can be sent, and it must be converted back to binary when it's received. ASP.NET handles this conversion automatically.

## How to create an HTML message

By default, email messages consist of plain text with no formatting. However, you can also create a formatted message by using HTML. You should know, though, that it's a best practice to include a plain text message as well as an HTML message. You do this by creating a multipart email message.

The reason for sending multipart emails is that some people have their mail clients set to only show text, or to only show HTML from trusted senders and text from all others. Then, if you don't include a text version of your email, most mail clients will strip the HTML tags from your email message. This can cause words to run together and other formatting problems. Additionally, visually impaired people who use screen readers can have trouble with HTML messages.

Figure 21-6 shows a SendConfirmation method that creates a multipart email message. The method first creates a MailMessage object and adds a from address, a to address, and a subject. Then, it calls the GetConfirmationMessage method twice: once for the plain text version and once for the HTML version of the body of the message. The GetConfirmationMessage method uses basic HTML to create the HTML message, and carriage returns in the text message. Note that the messages include the customer's first and last names, which are retrieved from a customer object that contains the customer data.

An HTML email message can include links to your website. However, you should avoid sending HTML that includes scripts or web form controls. Many mail servers will reject them because that kind of content is often malicious.

After loading the plain text message in the Body property of the MailMessage object and the HTML message in a local variable called html, the method creates an AlternateView object. The AlternateView class of the System.Net.Mail namespace allows you to specify copies of an email message in different formats. Usually you will use the static CreateAlternateViewFromString method of the AlternateView class to create the alternate message. The first parameter of this method is the html message, the second is the encoding type, and the third is the media type.

After creating the AlternateView object for the HTML message, the method adds it to the MailMessage object's AlternateViews collection. It then creates an SmtpClient object and sends the email.

You can see the result as it appears in the Papercut application at the top of this figure. Here, the message is displayed in HTML format because Papercut provides for that format. If you look at the Sections option for the message, though, you can see that the message was received in both text and HTML formats.
