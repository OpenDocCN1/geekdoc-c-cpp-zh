# Basic WebClient Example

The first example demonstrates the `WebClient.OpenRead` method. You will display the contents of the downloaded page in a `ListBox` control. To begin, create a new project as a standard C# Windows Forms application and add a `ListBox` called `listBox1` with the docking property set to `DockStyle.Fill`. At the beginning of the file, you need to add the `System.Net` and `System.IO` namespaces references to your list of using directives. You then make the following changes to the constructor of the main form:

```
public Form1()
{
    InitializeComponent();
    WebClient client = new WebClient();
    Stream strm = client.OpenRead("http://www.reuters.com");
    StreamReader sr = new StreamReader(strm);
    string line;

    while ((line = sr.ReadLine()) != null)
    {
        listBox1.Items.Add(line);
    }

    strm.Close();
}
```

In this example, you connect a `StreamReader` class from the `System.IO` namespace to the network stream. This allows you to obtain data from the stream as text through the use of higher-level methods, such as `ReadLine`. This is an excellent example of the point made in Chapter 24, “Manipulating Files and the Registry,” about the benefits of abstracting data movement into the concept of a stream. Figure 26-1 shows the results of running this sample code.

![](bbox=[0.15, 0.52, 0.7, 0.9])