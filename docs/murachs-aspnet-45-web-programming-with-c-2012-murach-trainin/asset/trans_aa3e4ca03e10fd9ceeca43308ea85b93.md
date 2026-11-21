

## 如何使用第三方 SMTP 服务器

开箱即用时，您的 ASP.NET 应用程序无法发送电子邮件。无论您使用 IIS Express 还是 IIS 的完整版本来托管应用程序，情况都是如此。因此，在您测试发送电子邮件的 ASP.NET 应用程序之前，必须安装一个 SMTP 服务器。

在早期版本的 Windows 中，您可以使用内置于 IIS 中的 SMTP 服务器。然而，现在 IIS 不再包含 SMTP 服务器，因此您需要获取一个独立的服务器。几个 SMTP 服务器可以从 Internet 免费下载。其中一个名为 smtp4dev，托管在 Microsoft 的 Codeplex 网站上。这个 SMTP 服务器专为开发环境设计。

图 20-2 描述了如何下载和使用 smtp4dev。它是一个虚拟 SMTP 服务器，通过拦截应用程序发送的电子邮件并在类似收件箱的界面中显示它们来工作。但是，不会发送任何电子邮件，这意味着您可以向任何电子邮件地址发送和接收电子邮件，而无需担心弄乱实际的收件箱。

一旦电子邮件消息进入 smtp4dev 的“收件箱”，您可以通过两种方式查看它。您可以单击 View 按钮，它将在默认邮件客户端中显示电子邮件消息。这将让您了解收到电子邮件的用户会看到什么样子。或者，您可以单击 Inspect 按钮，它将向您显示电子邮件的各个部分，例如文本和附件，并让您查看每个部分的源代码、标头和正文。

当您关闭或最小化用户界面时，它将被最小化到系统托盘。这意味着它仍在运行，当您的应用程序发送电子邮件时，您将在屏幕右下角收到通知，如本图所示。这与许多邮件客户端的工作方式类似。单击通知将在默认邮件客户端中打开电子邮件消息。这与界面打开时单击 View 按钮相同。

像许多免费的第三方实用程序一样，smtp4dev 有时会有点脾气乖戾。特别是，当您尝试发送电子邮件时，它偶尔会失败。如果发生这种情况，它通常在下一次尝试时会正常工作。一个副作用是，它提醒您编写代码以考虑 SMTP 失败。虽然这肯定不是开发者的初衷，但被提醒这一点是件好事，因为发送电子邮件和访问数据库之类的事情有时确实会失败，您应该相应地编写代码。

### 第三方 smtp4dev SMTP 服务器应用程序界面

![](img/5851b0288f4f8850a77a096ee3768af3_674_0.png)

### smtp4dev 最小化到系统托盘时的电子邮件通知

![](img/5851b0288f4f8850a77a096ee3768af3_674_1.png)

## 如何安装和使用 smtp4dev

- 在 http://smtp4dev.codeplex.com 上，单击 Downloads 并选择 Standalone 版本。将下载的 .exe 文件保存到方便的位置，例如桌面。
- 双击 .exe 文件以打开上面显示的用户界面。如果您关闭或最小化界面，它将被最小化到系统托盘。
- 要再次打开界面，请通过单击任务栏右下角的向上箭头打开系统托盘。然后，右键单击 smtp4dev 图标并单击 View Messages。
- 要完全退出 smtp4dev，请打开系统托盘，右键单击图标，然后选择 Exit。要再次启动 smtp4dev，请双击 .exe 文件。

### 描述

- 早期版本的 Windows 将 SMTP 服务器与 IIS 一起包含，但现在即使您安装了 IIS 的完整版本，也必须下载一个独立的 SMTP 服务器。一个流行的免费第三方开发用 SMTP 服务器名为 smtp4dev。

## 如何创建电子邮件消息

图 20-3 显示了用于创建电子邮件消息的 MailMessage 类的构造函数和属性。它还显示了 MailAddress 类的构造函数。此类用于创建存储在邮件消息的 From、To、CC 和 Bcc 属性中的地址。这些类属于 System.Net.Mail 命名空间。

本图中的第一个示例说明了如何使用这些类创建包含抄送 (cc) 的邮件消息。在这里，创建电子邮件消息所需的所有值都作为参数传递给方法。然后，方法的前三个语句为 from、to 和 cc 地址创建 MailAddress 对象。请注意，from 地址的 MailAddress 对象同时包含电子邮件地址和显示名称。当包含显示名称时，它会在邮件客户端的电子邮件列表中显示，而不是电子邮件地址。

此方法中的第四个语句使用 to 和 from MailAddress 对象创建 MailMessage 对象。然后，接下来的两个语句设置消息的 Subject 和 Body 属性。最后，最后一个语句将 cc MailAddress 对象添加到 CC 属性中的对象集合中。

本图中的第二个示例显示了如何创建与第一个示例相同的电子邮件，但不为发件人设置显示名称。要做到这一点，您使用 from 和 to 地址以及 subject 和 body 创建 MailMessage 对象。此示例还说明了如何为抄送创建 MailAddress 对象，并使用单个语句将其添加到对象集合中。

虽然本图中的示例创建将发送给单个收件人的消息，但您应该意识到您可以将消息发送给任意数量的收件人。要做到这一点，您需要使用此处显示的 MailMessage 类的第一个构造函数来创建一个空邮件消息。然后，您可以为发件人创建一个 MailAddress 对象并将其分配给消息的 From 属性。您还可以为每个收件人创建一个 MailAddress 对象，并将其添加到邮件消息的 To 属性返回的 MailAddress 对象集合中。例如，要创建将发送给两个人的消息，您的代码将类似于这样：

```
MailMessage msg = new MailMessage();
msg.From = new MailAddress("anne@murach.com");
msg.To.Add(new MailAddress("mike@murach.com"));
msg.To.Add(new MailAddress("maryd@techknowsolve.com"));
```

## MailMessage 类的构造函数和属性

| 构造函数 | 说明 |
| :--- | :--- |
| `MailMessage()` | 创建一个空邮件消息。 |
| `MailMessage(from, to)` | 使用指定为字符串或 MailAddress 对象的 to 和 from 地址创建邮件消息。 |
| `MailMessage(from, to, subject, body)` | 使用指定为字符串的 to 地址、from 地址、主题和正文创建邮件消息。 |
| 属性 | 说明 |
| From | 消息发件人的 MailAddress 对象。 |
| To | 消息收件人的 MailAddress 对象集合。 |
| Cc | 抄送收件人的 MailAddress 对象集合。 |
| Bcc | 密件抄送收件人的 MailAddress 对象集合。 |
| Subject | 消息的主题行。 |
| Body | 消息的正文。 |
| IsBodyHtml | 一个布尔值，指示消息正文是否包含 HTML。默认值为 False。 |
| Attachments | Attachment 对象的集合。 |
| AlternateViews | 用于多部分电子邮件的 AlternateView 对象集合。 |

## MailAddress 类的构造函数

| 构造函数 | 说明 |
| :--- | :--- |
| `MailAddress(address)` | 使用指定的地址字符串创建电子邮件地址。 |
| `MailAddress(address, displayName)` | 使用指定的地址和显示字符串创建电子邮件地址。 |

## 创建带抄送的电子邮件消息的代码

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

## 创建消息的另一种方式

```csharp
MailMessage msg = new MailMessage(fromAddress, toAddress, subject, body);
msg.CC.Add(new MailAddress(ccAddress));
```

### 图 20-3 如何创建电子邮件消息

