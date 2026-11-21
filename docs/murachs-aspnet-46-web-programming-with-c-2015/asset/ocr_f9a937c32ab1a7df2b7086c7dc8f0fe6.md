# An HTML email message with an embedded image

![](bbox=[0.153, 0.102, 0.725, 0.292])

# A method that sends a multipart email with an embedded image

```
```csharp
private void SendConfirmation(Customer customer, decimal total)
{
    MailMessage msg = new MailMessage(
        "halloween@murach.com", customer.EmailAddress);
    msg.Subject = "Order Confirmation";
    msg.Body = GetConfirmationMessage(customer, total, false);

    //create an alternate HTML view
    string html = GetConfirmationMessage(customer, total, true);
    AlternateView view = AlternateView
        .CreateAlternateViewFromString(html, null, "text/html");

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

private string GetConfirmationMessage(Customer c, decimal total, bool isHtml)
{
    if (isHtml)
        return "<html><head><title>Order confirmation</title></head>"
        + "<body><img src=cid:logoImage>"
        + "<br /><br /><h3>Thanks for your order, "
        + c.FirstName + " " + c.LastName + "!</h3>"
        + "<p>Your order total is " + total.ToString("c")
        + ".</p></body></html>";
    ...
}
```
```

# Description

+   • To embed an image as part of the HTML email, as opposed to including it as an attachment, you need to use the LinkedResource class of the System.Net.Mail namespace to hold the image and then refer to the image in the HTML code.