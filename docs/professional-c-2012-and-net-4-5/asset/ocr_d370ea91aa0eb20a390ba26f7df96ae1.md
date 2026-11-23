![](bbox=[0.14, 0.09, 0.8, 0.47])

FIGURE 26-7

# Printing Using the WebBrowser Control

Not only can users use the WebBrowser control to view pages and documents, they can also use the control to send these pages and documents to the printer for printing. To print the page or document being viewed in the control, simply use the following construct:

```
webBrowser1.Print();
```

As before, you do not need to view the page or document to print it. For instance, you can use the WebBrowser class to load an HTML document and print it without even displaying the loaded document. You can accomplish that as shown here:

```
WebBrowser wb = new WebBrowser();
wb.Navigate("http://www.wrox.com");
wb.Print();
```

# Displaying the Code of a Requested Page

In the beginning of this chapter, you used the WebRequest and the Stream classes to access a remote page to display the code of the requested page. You used the following code to accomplish this task:

```
public Form1()
{
    InitializeComponent();
    System.Net.WebClient client = new WebClient();
    Stream stream = client.OpenRead("http://www.wrox.com");
    StreamReader sr = new StreamReader(stream);
    string line;
}
```