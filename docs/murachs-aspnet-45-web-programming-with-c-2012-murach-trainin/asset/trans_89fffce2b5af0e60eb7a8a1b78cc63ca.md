

## 包含文本和 HTML 的多部分电子邮件消息

![](img/5851b0288f4f8850a77a096ee3768af3_682_0.png)

## 发送多部分电子邮件消息的方法

```csharp
private void SendConfirmation(Customer customer, decimal total)
{
    MailMessage msg = new MailMessage(
        "halloween@murach.com", customer.EmailAddress);
    msg.Subject = "Order Confirmation";
    msg.Body = GetConfirmation(customer, total, false);

    //create an alternate HTML view
    string html = GetConfirmation(customer, total, true);
    AlternateView htmlView = AlternateView
        .CreateAlternateViewFromString(html, null, "text/html");

    //add the HTML view to the message and send
    msg.AlternateViews.Add(htmlView);
    SmtpClient client = new SmtpClient("localhost");
    client.Send(msg);
}
```

```csharp
private string GetConfirmation(Customer c, decimal total, bool isHtml)
{
    if (isHtml)
        return "<html><head><title>Order confirmation</title></head>"
            + "<body><h3>Thanks for your order, "
            + c.FirstName + " " + c.LastName + "</h3>"
            + "<p>Your order total is " + total.ToString("c")
            + ".</p></body></html>";
    else
        return "Thanks for your order, "
            + c.FirstName + " " + c.LastName + "!\n\n"
            + "Your order total is " + total.ToString("c") + ".";
}
```

## 描述

- System.Net.Mail 命名空间的 AlternateView 类允许在电子邮件中同时包含文本和 HTML 格式，这被视为最佳实践。

## 如何创建带有嵌入图像的 HTML 消息

有时您希望 HTML 中包含图像。这些称为嵌入图像，它们与附加到电子邮件的图像不同，因为嵌入图像出现在消息的 HTML 中。

图 20-7 显示了如何在多部分电子邮件消息中嵌入图像。此代码使用您刚才看到的 SendConfirmation 方法，但有两个重要区别。首先，使用 System.Net.Mail 命名空间的 LinkedResource 类来包含图像。该类表示嵌入在电子邮件中的外部资源。

例如，在本图中，SendConfirmation 方法使用 HttpServerUtility 对象的 MapPath 方法获取嵌入图像的文件路径。然后，它将此文件路径传递给 LinkedResource 对象的构造函数。这将创建一个名为 img 的对象，表示嵌入图像。最后，它将 img 对象的 ContentId 属性设置为 "logoImage"。此最后一步至关重要，因为这是您将用于向 HTML 添加图像的名称。

代码中的另一个更改在 GetConfirmation 方法中，其中向 HTML 添加了一个图像元素。这里的关键步骤是，img 元素的 src 属性需要指向嵌入图像的 ContentId (cid)。在本图的示例中，图像标记的 src 属性设置为 cid:logoImage，不带引号。

## 带有嵌入图像的 HTML 电子邮件消息

![](img/5851b0288f4f8850a77a096ee3768af3_684_0.png)

感谢您的订购，Anne Boehm！
您的订单总额为 $171.92。

## 发送带有嵌入图像的多部分电子邮件的方法

```csharp
private void SendConfirmation(Customer customer, decimal total)
{
    MailMessage msg = new MailMessage(
        "halloween@murach.com", customer.EmailAddress);
    msg.Subject = "Order Confirmation";
    msg.Body = GetConfirmation(customer, total, false);
    //create an alternate HTML view
    string html = GetConfirmation(customer, total, true);
    AlternateView view = AlternateView.CreateAlternateViewFromString(html, null, "text/html");
    //link and identify the image to embed
    string imgPath = Server.MapPath("Images/banner.jpg");
    LinkedResource img = new LinkedResource(imgPath);
    img.ContentId = "logoImage";
    //add the image to the HTML view, the view to the message, and send
    view.LinkedResources.Add(img);
    msg.AlternateViews.Add(view);
    SmtpClient client = new SmtpClient("localhost");
    client.Send(msg);
}
private string GetConfirmation(Customer customer, decimal total, bool isHTML)
{
    if (isHTML)
    {
        return "<html><head><title>Order confirmation</title></head>"
            + "<body><img src=cid:logoImage>"
            + "<br /><br /><h3>Thanks for your order, "
            + customer.FirstName + " "
            + customer.LastName + "!</h3>"
            + "<p>Your order total is " + total.ToString("c")
            + ".</p></body></html>";
    }
    ...
}
```

## 描述

- 要将图像作为 HTML 电子邮件的一部分嵌入，而不是将其作为附件包含，您需要使用 System.Net.Mail 命名空间的 LinkedResource 类来保存图像，然后在 HTML 代码中引用该图像。

## 如何使用自定义错误处理

当 ASP.NET 应用程序中发生错误时，会引发异常。然后，如果应用程序未处理该异常，将显示 ASP.NET 服务器错误页。此页包括错误消息、引发未处理异常的源代码部分以及其他调试信息。由于此类错误页通常不适合应用程序的用户，因此您通常会在测试整个网站但在上线之前，用自定义错误页替换通用错误页。

## 自定义错误处理简介

图 20-8 描述了您可以用来显示自定义错误页的四种技术。根据您的应用程序，您可能需要使用其中一种或多种技术。

第一种技术是将可能生成异常的代码包含在 try-catch 语句的 try 块中。然后，如果确实发生异常，您可以重定向到自定义错误页。

第二种技术是在页面的代码隐藏文件中编写 Page_Error 方法。每当页面上发生未处理异常时，都会调用此方法。然后，在 Page_Error 方法中，您将用户重定向到自定义错误页。

第三种技术是在 global.asax 文件中编写 Application_Error 方法。每当没有 Page_Error 方法的页面上发生未处理异常时，都会调用此方法。然后，Application_Error 方法可以将用户重定向到自定义错误页。

第四种技术是使用 web.config 文件中的 customErrors 元素来指定自定义错误页。当发生常见的 HTTP 错误（例如 404 – 未找到错误）时，使用此技术显示自定义错误页。

## 浏览器中的自定义错误页

![](img/5851b0288f4f8850a77a096ee3768af3_686_0.png)

## 发生异常时显示自定义错误页的四种方式

- 使用 try-catch 语句在异常发生时捕获异常，然后重定向或传输到自定义错误页。
- 使用代码隐藏文件中的 Page_Error 方法在页面级别捕获未处理异常，然后重定向或传输到自定义错误页。
- 使用 global.asax 文件中的 Application_Error 方法在应用程序级别捕获未处理异常，然后重定向或传输到自定义错误页。
- 使用 web.config 文件的 customErrors 元素指定针对特定类型 HTTP 错误显示的自定义错误页。

## 描述

- 如果发生不可恢复的错误，大多数应用程序会显示自定义错误页以通知用户已发生问题。
- 在显示自定义错误页之前，C# 代码通常会执行其他处理，例如将错误记录在错误日志中，或向支持人员发送电子邮件消息，告知他们已发生问题。

图 20-8 自定义错误处理简介

## 如何获取和使用错误的 Exception 对象

图 20-9 显示了如何使用 Exception 和 HttpServerUtility 类的属性和方法来获取和使用错误的 Exception 对象。这是包含已发生异常信息的对象。本图中的示例展示了其工作原理。

第一个示例展示了如何使用 try-catch 语句获取 Exception 对象。在此，如果 try 块中的任何语句引发异常，catch 块将捕获 Exception 对象。您可以在代码隐藏或类文件的任何方法中使用此技术。

第二个示例展示了如何在 Page_Error 方法中获取 Exception 对象。如果异常未被代码隐藏文件的其他方法处理，则会自动执行此方法。在此，您使用 Server 对象的 GetLastError 方法，该对象通过页面的 Server 属性访问。

第三个示例展示了如何在 global.asax 文件的 Application_Error 方法中获取 Exception 对象。如果异常未被代码隐藏文件中的任何方法（包括 Page_Error 方法）处理，则会自动执行此方法。但是，在 Application_Error 方法中，GetLastError 方法不会返回正确的 Exception 对象。这是因为如果发生异常且该异常未被 try-catch 语句或 Page_Error 方法处理，则会引发名为 HttpUnhandledException 的第二个异常。结果，GetLastError 方法返回 HttpUnhandledException 异常，而不是最初导致错误的异常。要访问原始异常，必须使用 GetLastError 方法返回的 Exception 对象的 InnerException 属性。

您可能认为可以使用 ClearError 方法清除 HttpUnhandledException 异常，然后使用 GetLastError 获取原始异常，但这行不通。这是因为只能使用 GetLastError 获取最后发生异常的 Exception 对象。在此情况下，即为 HttpUnhandledException 异常。

第四个示例展示了在测试应用程序时如何使用 Exception 对象的属性。在此，使用 HttpResponse 对象的 Write 方法在页面上显示 Message 和 Source 属性。请注意，在执行此方法之前，使用 Server 对象的 ClearError 方法来清除错误。这样，就不会显示 ASP.NET 服务器错误页。

