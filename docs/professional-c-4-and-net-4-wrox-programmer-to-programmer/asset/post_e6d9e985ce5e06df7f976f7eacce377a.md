
## Authentication

Another property in the `WebRequest` class is the `Credentials` property. If you need authentication credentials to accompany your request, then you can create an instance of the `NetworkCredential` class (also from the `System.Net` namespace) with a username and password. You can place the following code before the call to `GetResponse()`:

```csharp
NetworkCredential myCred = new NetworkCredential("myusername", "mypassword");
wrq.Credentials = myCred;
```

## Working with Proxies

You will find in enterprises that many firms must deal with a proxy server to make any type of HTTP or FTP request. Many times, the proxy server, which routes all the organization’s requests and responses, uses some form of security (usually a username and a password). For your applications that use the `WebClient` or the `WebRequest` objects, you might need to take these proxy servers into account. As with the preceding `NetworkCredential` object, you are going to want to use the `WebProxy` object _before_ you make a call to make the actual request:

```csharp
WebProxy wp = new WebProxy("192.168.1.100", true);
wp.Credentials = new NetworkCredential("user1", "user1Password");
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
wrq.Proxy = wp;
WebResponse wrs = wrq.GetResponse();
```

If you also require a designation of the user’s domain in addition to its credentials, then you would use a different signature on the `NetworkCredential` instantiation:

```csharp
WebProxy wp = new WebProxy("192.168.1.100", true);
wp.Credentials = new NetworkCredential("user1", "user1Password", "myDomain");
WebRequest wrq = WebRequest.Create("http://www.reuters.com");
wrq.Proxy = wp;
WebResponse wrs = wrq.GetResponse();
```

## Asynchronous Page Requests

An additional feature of the `WebRequest` class is the ability to request pages asynchronously. This feature is significant because there can be quite a long delay between sending a request to a host and receiving the response. Methods such as `WebClient.DownloadData()` and `WebRequest.GetResponse()` will not return until the response from the server is complete. You might not want your application frozen due to a long period of inactivity, and in such scenarios it is better to use the `BeginGetResponse()` and `EndGetResponse()` methods. `BeginGetResponse()` works asynchronously and returns almost immediately to the caller. You can then perform other work while waiting to retrieve the response from the server. Instead of returning a `WebResponse` object, `BeginGetResponse()` returns an object implementing the `IAsyncResult` interface. With this interface, you can poll or wait for the response to become available and then invoke `EndGetResponse()` to gather the results.

You can also pass a callback delegate into the `BeginGetResponse()` method. The target of a callback delegate is a method returning `void` and accepting an `IAsyncResult` reference as a parameter. When the worker thread is finished gathering the response, the runtime invokes the callback delegate to inform you of the completed work. As shown in the following code, calling `EndGetResponse()` in the callback method allows you to retrieve the `WebResponse` object:

```csharp
public Form1()
{
    InitializeComponent();
    WebRequest wrq = WebRequest.Create("http://www.reuters.com");
    wrq.BeginGetResponse(new AsyncCallback(OnResponse), wrq);
}
protected static void OnResponse(IAsyncResult ar)
{
    WebRequest wreq = (WebRequest)ar.AsyncState;
    WebResponse wrs = wreq.EndGetResponse(ar);
    // read the response...
}
```

Notice that you can retrieve the original WebRequest object by passing the object as the second parameter to BeginGetResponse(). The second parameter is an object reference known as the state parameter. During the callback method, you can retrieve the same state object using the AsyncState property of IAsyncResult.

## DISPLAYING OUTPUT AS AN HTML PAGE

The examples so far in this chapter show how the .NET base classes make it very easy to download and process data from the Internet. However, so far you have displayed files only as plain text. Quite often, you will want to view an HTML file in an Internet Explorer-style interface in which the rendered HTML allows you to see what the web document actually looks like. Unfortunately, there is no .NET version of Microsoft's Internet Explorer, but that does not mean that you cannot easily accomplish this task.

Before the release of the .NET Framework 2.0, you could make reference to a Component Object Model (COM) object that was an encapsulation of Internet Explorer and use the .NET-interop capabilities to have aspects of your application work as a browser. Now, since the release of the .NET Framework 2.0, you can use the built-in WebBrowser control available for your Windows Forms applications.

The WebBrowser control encapsulates the COM object even further and makes the tasks that were once more complicated, even easier. In addition to the WebBrowser control, another option is to use the programmatic ability to call up Internet Explorer instances from your code.

When not using the new WebBrowser control, you can programmatically start an Internet Explorer process and navigate to a web page using the Process class in the System.Diagnostics namespace:

```csharp
Process myStart = new Process();
myStart.StartInfo.FileName = "iexplore.exe";
myStart.StartInfo.Arguments = "http://www.wrox.com";
myStart.Start();
```

However, the preceding code launches Internet Explorer as a separate window. Your application has no connection to the new window and therefore cannot control the browser.

Using the new WebBrowser control, however, allows you to display and control the browser as an integrated part of your application. The new WebBrowser control is quite sophisticated, featuring a large number of methods, properties, and events.

## Allowing Simple Web Browsing from Your Applications

For the sake of simplicity, start by creating a Windows Forms application that simply has a TextBox control and a WebBrowser control. You will build the application so that the end user will simply enter a URL into the text box and press Enter, and the WebBrowser control will do all the work of fetching the web page and displaying the resulting document.

In Visual Studio 2010 Designer, your application should look like Figure 24-3.

With this application, when the end user types a URL and presses Enter, this key press will register with the application. Then the WebBrowser control will go off to retrieve the requested page, subsequently displaying it in the control itself.

![](img/70ec1e507fa16a933b9a183760a019c9_705_0.png)

FIGURE 24-3

The code behind this application is illustrated here:

```csharp
using System;
using System.Windows.Forms;

namespace Browser
{
    partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (e.KeyChar == (char)13)
            {
                webBrowser1.Navigate(textBox1.Text);
            }
        }
    }
}
```

code download Browser.sln

From this example, you can see that each key press that the end user makes in the text box is captured by the textBox1_KeyPress event. If the character input is a carriage return (a press of the Enter key, which is (char)13), then you take action with the WebBrowser control. Using the WebBrowser control's Navigate method, you specify the URL (as a string) using the textBox1.Text property. The end result is shown in Figure 24-4.

![](img/70ec1e507fa16a933b9a183760a019c9_706_0.png)

FIGURE 24-4

## Launching Internet Explorer Instances

It might be that you are not interested in hosting a browser inside your application, as shown in the previous section, but instead are only interested in allowing the user to find your web site in a typical browser (for example, by clicking a link inside your application). For an example of this task, create a Windows Forms application that has a LinkLabel control on it. For instance, you can have a form that has a LinkLabel control on it that states “Visit our company web site”.

When you have this control in place, use the following code to launch your company’s web site in an independent browser as opposed to directly being in the form of your application:

```csharp
private void linkLabel1_LinkClicked(object sender, LinkLabelLinkClickedEventArgs e)
{
    WebBrowser wb = new WebBrowser();
    wb.Navigate("http://www.wrox.com", true);
}
```

In this example, when the LinkLabel control is clicked by the user, a new instance of the WebBrowser class is created. Then, using the WebBrowser class’s Navigate( ) method, the code specifies the location of the web page as well as a Boolean value that specifies whether this endpoint should be opened within the Windows Forms application (a false value) or from within an independent browser (using a true value). By default, this is set to false. With the preceding construct, when the end user clicks the link found in the Windows application, a browser instance will be instantiated, and the Wrox web site at www.wrox.com will be launched.

## Giving Your Application More IE-Type Features

In the previous example, in which you used the WebBrowser control directly in the Windows Forms application, you may notice that when you click on the links contained in the page, the text within the TextBox control is not updated to show the URL of the exact location where you are in the browsing process. You can fix this by listening for events coming from the WebBrowser control and adding handlers to the control.
