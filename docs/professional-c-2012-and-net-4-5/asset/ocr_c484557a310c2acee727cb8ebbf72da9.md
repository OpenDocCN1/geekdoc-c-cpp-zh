```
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
        buttonBack.Enabled = true;
    else
        buttonBack.Enabled = false;
    if (webBrowser1.CanGoForward)
        buttonForward.Enabled = true;
    else
        buttonForward.Enabled = false;
}
}
```

Many different activities are occurring in this example because there are many options for the end user using this application. For each of the button-click events, a specific WebBrowser class method is assigned as the action to initiate. For instance, for the Back button on the form, you simply use the WebBrowser