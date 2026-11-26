messages easily enough from a web service so the best place to add the new method is probably the UserInformationService class. The new method does not return anything to the client and it doesn't make use of any LINQ to SQL entities, so it should be marked with the [Invoke] attribute in order for it to be exposed by the WCF RIA Services Framework. The following code snippet shows a SendEmail method that uses the ASP.NET SmtpClient class to actually send the message.

![](bbox=[0.1, 0.2, 0.15, 0.26])

```
[Invoke]
public void SendEmail(string subject, string text, string toaddress,
    string fromaddress)
{
    MailMessage message = new MailMessage();
    SmtpClient server = new SmtpClient("localhost");

    message.From = new MailAddress(fromAddress);
    message.Subject = subject;
    message.Body = text;
    message.IsBodyHtml = true;
    message.To.Add(new MailAddress(toAddress));

    server.Timeout = 10000;
    server.Send(message);
}
```

# Code snippet UserInformationService.cs

In the preceding code, the specified mail server is set to localhost. You need to modify this to reflect a valid SMTP mail server to which you have access when you add this functionality to your own applications. In this case, it just so happens that for Discount ASP.NET hosted sites localhost is a valid SMTP mail server, so if you end up using this hosting provider for your own applications this code will be directly portable.

Once you have a method that you can use to send an e-mail to the administrator, it's time to work on the code behind for the contact page. To prevent automated submissions, you want to display a CAPTCHA image and force the visitor to enter the displayed text in order to send any message. So, you need to create some random text and convert that text into an image for display. The best place to do this is in the OnNavigatedTo event handler. In the following code, seven random numbers are converted into a string and inserted into a TextBlock control. This dynamically created string is then stored so that it can be compared to what the user enters in the TextBox. Next, the TextBlock is converted into an image using the new WriteableBitmap class that is now available in Silverlight 4. Finally, the newly created image is copied to the placeholder Image control so that it will be displayed when the page is loaded.

![](bbox=[0.1, 0.78, 0.15, 0.84])

```
private string captchaKey = "";

protected override void OnNavigatedTo(NavigationEventArgs e)
{
    TextBlock captchaText = new TextBlock();
    captchaText.FontSize = 22;
```