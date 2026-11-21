

## 如何发送电子邮件消息

创建电子邮件消息后，您将使用图 21-4 表中所示的 SmtpClient 类发送它。您使用的技术取决于您发送的消息以及是否已为应用程序设置 SMTP 配置设置。

要设置 SMTP 配置设置，您将此图中第一个示例所示的代码添加到应用程序的 Web.config 文件中。这里，smtp 元素指定电子邮件的发件地址。然后，network 元素指定要使用的主机服务器名称和端口号。需要注意的是，此处显示的服务器名称 localhost 不一定指 IIS。相反，它指安装在本地计算机上的 SMTP 服务器。

此图中第二个示例展示了如何使用 Web.config 文件中的设置发送消息。使用此技术时，创建 SmtpClient 对象时无需指定 SMTP 服务器的名称或端口。相反，这些设置从 Web.config 文件的 smtp 元素中获取。

第二个示例还说明了如何发送存储在 MailMessage 对象中的消息。为此，您只需在 Send 方法上指定 MailMessage 对象的名称即可。

如果您未设置 SMTP 配置选项，或想要覆盖这些选项，可以在创建 SmtpClient 对象时指定服务器的域名。此图中第三个示例对此进行了说明。这里，指定名称 "localhost"，因此将使用本地计算机上的 SMTP 服务器。请注意，使用本地服务器时，无需指定端口号。这是因为默认端口号为 25，这也是 SMTP 服务器的默认端口。但是，如果您使用不同端口的服务器，则必须指定端口号。

第三个示例还说明了如何在不创建 MailMessage 对象的情况下发送邮件消息。为此，您只需将发件地址、收件地址、主题和正文文本传递给 Send 方法。然后，Send 方法为您创建 MailMessage 对象并发送它。如果消息为简单文本格式、您无需将消息发送给多个人、您无需将消息副本发送给任何人以及您无需随消息发送附件，则可以使用此格式的 Send 方法。

## SmtpClient 类的构造函数和方法

| 构造函数 | 说明 |
| :--- | :--- |
| `SmtpClient()` | 使用 Web.config 文件中指定的设置创建客户端。 |
| `SmtpClient(name)` | 创建可将电子邮件发送到指定 SMTP 服务器的客户端。 |
| `SmtpClient(name, port)` | 创建可将电子邮件发送到指定 SMTP 服务器和端口的客户端。 |
| 方法 | 说明 |
| `Send(message)` | 发送指定的 MailMessage 对象。 |
| `Send(from, to, subject, body)` | 使用指定的 from、to、subject 和 body 字符串创建并发送电子邮件消息。 |

## Web.config 文件中的 SMTP 配置设置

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

## 使用 Web.config 文件中设置发送消息的代码

```
SmtpClient client = new SmtpClient();
client.Send(msg);
```

## 创建并发送消息到指定服务器的代码

```
SmtpClient client = new SmtpClient("localhost");
client.Send(fromAddress, toAddress, subject, body);
```

## 说明

- 要发送电子邮件消息，您使用 System.Net.Mail 命名空间中的 SmtpClient 类。
- 您可以将 SmtpClient 类所需的 SMTP 配置设置存储在应用程序的 Web.config 文件中，也可以在创建 SmtpClient 类的实例时指定这些设置。

## 如何将附件添加到电子邮件消息

附件是随电子邮件消息一起发送的文件。最常见的附件类型是文本文件、文字处理文档、电子表格、照片以及声音和视频文件等其他媒体文件。

图 21-5 展示了如何创建附件并将其添加到电子邮件消息中。使用 Attachment 类创建附件对象后，您将该对象添加到邮件消息的 Attachments 集合中。然后，您可以发送消息。

请注意，此图中的代码示例使用 HttpServerUtility 对象的 MapPath 方法获取要附加文档的文件路径。这是获取文件路径的好方法，因为这意味着当您从开发服务器移动到生产服务器且文件路径更改时，无需调整此代码。

由于 SMTP 协议旨在发送文本消息而非二进制文件，因此任何二进制文件的电子邮件附件在发送前都必须转换为文本格式。然后，收到文本附件时，必须将其转换回二进制文件。幸运的是，ASP.NET 会为您处理此转换。

## 创建附件的语法

```
new Attachment(fileName)
```

## 创建新附件并将其添加到消息的一种方法

```
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
string fileName = Server.MapPath("Attachments/ReturnPolicy.docx");
Attachment attach = new Attachment(fileName);
msg.Attachments.Add(attach);
```

## 创建新附件并将其添加到消息的另一种方法

```
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
string fileName = Server.MapPath("Attachments/ReturnPolicy.docx");
msg.Attachments.Add(new Attachment(fileName));
```

## 说明

- 附件是随电子邮件消息一起发送的文件。收件人收到电子邮件消息后，可以打开或保存附件。
- 要将附件添加到电子邮件消息中，您使用 Attachment 类创建附件。然后，您使用 MailMessage 类的 Attachments 集合的 Add 方法将附件添加到消息中。
- 如果电子邮件附件包含二进制文件，则在发送前必须将其转换为文本，并在收到时将其转换回二进制。ASP.NET 会自动处理此转换。

## 如何创建 HTML 消息

默认情况下，电子邮件消息由不带格式的纯文本组成。但是，您也可以使用 HTML 创建格式化消息。不过，您应该知道，最佳实践是同时包含纯文本消息和 HTML 消息。您可以通过创建多部分电子邮件消息来实现这一点。

发送多部分电子邮件的原因是，有些人将其邮件客户端设置为仅显示文本，或仅显示来自可信发件人的 HTML 和来自其他所有人的文本。然后，如果您不包含电子邮件的文本版本，大多数邮件客户端会从您的电子邮件消息中删除 HTML 标记。这可能导致单词连在一起以及其他格式问题。此外，使用屏幕阅读器的视障人士可能会在 HTML 消息中遇到困难。

图 21-6 显示了一个 SendConfirmation 方法，该方法创建多部分电子邮件消息。该方法首先创建一个 MailMessage 对象并添加发件地址、收件地址和主题。然后，它两次调用 GetConfirmationMessage 方法：一次用于消息正文的纯文本版本，一次用于 HTML 版本。GetConfirmationMessage 方法使用基本 HTML 创建 HTML 消息，并在文本消息中使用回车符。请注意，消息包括客户的名和姓，这些信息从包含客户数据的客户对象中检索。

HTML 电子邮件消息可以包含指向您网站的链接。但是，您应避免发送包含脚本或 Web 窗体控件的 HTML。许多邮件服务器会拒绝它们，因为此类内容通常具有恶意。

在将纯文本消息加载到 MailMessage 对象的 Body 属性中，并将 HTML 消息加载到名为 html 的局部变量中后，该方法创建一个 AlternateView 对象。System.Net.Mail 命名空间的 AlternateView 类允许您指定不同格式的电子邮件消息副本。通常，您将使用 AlternateView 类的静态 CreateAlternateViewFromString 方法创建备用消息。此方法的第一个参数是 HTML 消息，第二个是编码类型，第三个是媒体类型。

为 HTML 消息创建 AlternateView 对象后，该方法将其添加到 MailMessage 对象的 AlternateViews 集合中。然后，它创建一个 SmtpClient 对象并发送电子邮件。

您可以看到此图顶部 Papercut 应用程序中显示的结果。这里，消息以 HTML 格式显示，因为 Papercut 支持该格式。但是，如果您查看消息的 Sections 选项，可以看到该消息同时以文本和 HTML 格式接收。

