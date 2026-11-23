
Updating the form's title with the title of the HTML page is easy. You just need to use the Navigated event and update the Text property of the form:

```csharp
private void webBrowser1_Navigated(object sender, EventArgs e)
{
    this.Text = webBrowser1.DocumentTitle.ToString();
}
```

In this case, when the WebBrowser control moves onto another page, the Navigated event will fire, and this will cause the form's title to change to the title of the page being viewed. In some instances when working with pages on the Web, even though you have typed in a specific address, you are going to be redirected to another page altogether. You are most likely going to want to reflect this in the textbox (address bar) of the form; to do this, you change the form's text box based on the complete URL of the page being viewed. To accomplish this task, you can use the WebBrowser control's Navigated event as well:

```csharp
private void webBrowser1_Navigated(object sender, WebBrowserNavigatedEventArgs e)
{
    textBox1.Text = webBrowser1.Url.ToString();
    this.Text = webBrowser1.DocumentTitle.ToString();
}
```

In this case, when the requested page has finished downloading in the WebBrowser control, the Navigated event is fired. In your case, you simply update the Text value of the textBox1 control to the URL of the page. This means that after a page is loaded in the WebBrowser control's HTML container, and if the URL changes in this process (for instance, if there is a redirect), then the new URL will be shown in the text box. If you employ these steps and navigate to the Wrox web site (www.wrox.com), then you will notice that the page's URL will immediately change to www.wrox.com/wileycd/. This process also means that if the end user clicks one of the links contained within the HTML view, then the URL of the newly requested page will also be shown in the text box.

Now if you run the application with the preceding changes in place, you will find that the form's title and address bar work as they do in Microsoft's Internet Explorer, as demonstrated in Figure 24-5.

![](img/70ec1e507fa16a933b9a183760a019c9_707_0.png)

The next step is to create an IE-like toolbar that will allow the end user to control the `WebBrowser` control a little better. This means that you will incorporate buttons such as Back, Forward, Stop, Home, and Refresh. Rather than using the `ToolBar` control, you will just add a set of button controls at the top of the form where you currently have the address bar. Add five buttons to the top of the control, as illustrated in Figure 24-6.

In this example, the text on the button face is changed to indicate the function of the button. Of course, you can even go as far as to use a screen capture utility to “borrow” button images from IE and use those. The buttons should be named `buttonBack`, `buttonForward`, `buttonStop`, `buttonRefresh`, and `buttonHome`. To get the resizing to work properly, make sure that you set the `Anchor` property of the three buttons on the right to `Top, Right`.

On startup, `buttonBack`, `buttonForward`, and `buttonStop` should be disabled because there is no point to the buttons if there is no initial page loaded in the `WebBrowser` control. You will later tell the application when to enable and disable the Back and Forward buttons yourself, depending on where the user is in the page stack. In addition, when a page is being loaded, you will need to enable the Stop button — but also, you will need to disable the Stop button when the page has finished being loaded. You will also have a Submit button on the page that will allow for the submission of the URL being requested.

![](img/70ec1e507fa16a933b9a183760a019c9_708_0.png)

First, however, you will add the functionality behind the buttons. The `WebBrowser` class itself has all the methods that you need, so this is all very straightforward:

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

        private void webBrowser1_Navigated(object sender,
            WebBrowserNavigatedEventArgs e)
        {
            textBox1.Text = webBrowser1.Url.ToString();
            this.Text = webBrowser1.DocumentTitle.ToString();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            buttonBack.Enabled = false;
            buttonForward.Enabled = false;
            buttonStop.Enabled = false;

            this.webBrowser1.CanGoBackChanged +=
                new EventHandler(webBrowser1_CanGoBackChanged);
            this.webBrowser1.CanGoForwardChanged =
                new EventHandler(webBrowser1_CanGoForwardChanged);
            this.webBrowser1.DocumentTitleChanged +=
                new EventHandler(webBrowser1_DocumentTitleChanged);
        }

        private void buttonBack_Click(object sender, EventArgs e)
        {
            webBrowser1.GoBack();
            textBox1.Text = webBrowser1.Url.ToString();
        }

        private void buttonForward_Click(object sender, EventArgs e)
        {
            webBrowser1.GoForward();
            textBox1.Text = webBrowser1.Url.ToString();
        }

        private void buttonStop_Click(object sender, EventArgs e)
        {
            webBrowser1.Stop();
        }

        private void buttonHome_Click(object sender, EventArgs e)
        {
            webBrowser1.GoHome();
            textBox1.Text = webBrowser1.Url.ToString();
        }

        private void buttonRefresh_Click(object sender, EventArgs e)
        {
            webBrowser1.Refresh();
        }

        private void buttonSubmit_Click(object sender, EventArgs e)
        {
            webBrowser1.Navigate(textBox1.Text);
        }
    }
}
```

```csharp
private void webBrowser1_Navigating(object sender,
    WebBrowserNavigatingEventArgs e)
{
    buttonStop.Enabled = true;
}

private void webBrowser1_DocumentCompleted(object sender,
    WebBrowserDocumentCompletedEventArgs e)
{
    buttonStop.Enabled = false;
    if (webBrowser1.CanGoBack)
    {
        buttonBack.Enabled = true;
    }
    else
    {
        buttonBack.Enabled = false;
    }
    if (webBrowser1.CanGoForward)
    {
        buttonForward.Enabled = true;
    }
    else
    {
        buttonForward.Enabled = false;
    }
}
```

code download Browser.sln

Many different activities are going on in this example because there are so many options for the end user when using this application. For each of the button-click events, there is a specific WebBrowser class method assigned as the action to initiate. For instance, for the Back button on the form, you simply use the WebBrowser control's GoBack() method; for the Forward button you have the GoForward() method; and for the others, you have methods such as Stop(), Refresh(), and GoHome(). This makes it fairly simple and straightforward to create a toolbar that will give you action similar to that of Microsoft's Internet Explorer.

When the form is first loaded, the Form_Load event disables the appropriate buttons. From there, the end user can enter a URL into the text box and click the Submit button to have the application retrieve the desired page.

To manage the enabling and disabling of the buttons, you must key in to a couple of events. As mentioned before, whenever downloading begins, you need to enable the Stop button. For this, you simply added an event handler for the Navigating event to enable the Stop button:

```csharp
private void webBrowser1_Navigating(object sender,
    WebBrowserNavigatingEventArgs e)
{
    buttonStop.Enabled = true;
}
```

Then, the Stop button is again disabled when the document has finished loading:

```csharp
private void webBrowser1_DocumentCompleted(object sender,
    WebBrowserDocumentCompletedEventArgs e)
{
    buttonStop.Enabled = false;
}
```

Enabling and disabling the appropriate Back and Forward buttons really depends on the ability to go backward or forward in the page stack. This is achieved by using both the CanGoForwardChanged() and the CanGoBackChanged() events:

```csharp
private void webBrowser1_CanGoBackChanged(object sender, EventArgs e)
{
    if (webBrowser1.CanGoBack)
        buttonBack.Enabled = true;
    else
        buttonBack.Enabled = false;
}
```

```csharp
private void webBrowser1_CanGoForwardChanged(object sender, EventArgs e)
{
    if (webBrowser1.CanGoForward)
        buttonForward.Enabled = true;
    else
        buttonForward.Enabled = false;
}
```

Run the project now, visit a web page, and click through a few links. You should also be able to use the toolbar to enhance your browsing experience. The end product is shown in Figure 24-7.

![](img/70ec1e507fa16a933b9a183760a019c9_711_0.png)

FIGURE 24-7
