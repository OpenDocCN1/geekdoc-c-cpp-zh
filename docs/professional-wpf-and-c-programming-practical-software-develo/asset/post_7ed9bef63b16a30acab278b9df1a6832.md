
![](img/f685298421d5753c51fd9d68f58028f7_318_0.png)

Let's look at examples of how we can call ConvertWordToXps method.

### Show Word Document – C# Code

```csharp
private void ShowWordDocument (string fileName)
{
    string path = Path.GetDirectoryName (fileName);
    string name = Path.GetFileNameWithoutExtension (
        fileName);

    documentViewer.Document =
        ConvertWordToXps (fileName, Path.GetDirectoryName (fileName)+name+".1.xps").GetFixedDocumentSequence();
}
```

Once you make the above changes, and run the program in Visual Studio you will see the following output.

![](img/f685298421d5753c51fd9d68f58028f7_319_0.png)

After converted word document to Xps document, you can see output like.

![](img/f685298421d5753c51fd9d68f58028f7_320_0.png)

## 1.4. FixedDocument Class

Hosts a portable, high fidelity, fixed-format document with read access for user text selection, keyboard navigation, and search.

> Note: 'The links below are provided for further information of FixedDocument class definition: https://docs.microsoft.com/en-us/dotnet/api/system.windows.documents.fixeddocument?view=netframework-4.7.2'

Here is source code of using the FixedDocument class of loading the Text file name DocumentsInWPF.txt which store in bin/Debug folder.

### FixedDocument class – C# Code

```csharp
private void ShowTextDocument (string fileName)
{
    // Initializes the FixedDocument object
    FixedDocument fixedDocument = new FixedDocument ();
    // Configure FixedDocument object for printing
    fixedDocument.DocumentPaginator.PageSize
    = new Size (900, 1200);
    string content = GetTextContent (fileName);

    PageContent pageContent = new PageContent ();
    FixedPage fixedPage = new FixedPage ();
    TextBlock textBlock = new TextBlock ();
    fixedPage.Width =
    fixedDocument.DocumentPaginator.PageSize.Width - 50;
    fixedPage.Height =
    fixedDocument.DocumentPaginator.PageSize.Height;

    textBlock.TextWrapping = TextWrapping.Wrap;
    textBlock.Width = fixedPage.Width - 100;

    textBlock.Margin = new Thickness (50);

    textBlock.Text = content;
    fixedPage.Children.Add (textBlock);
    ((System.Windows.Markup.IAddChild)pageContent).
    AddChild (fixedPage);
    fixedDocument.Pages.Add (pageContent);
    documentViewer.Document = fixedDocument;
}
```

The program output is also shown below.

![](img/f685298421d5753c51fd9d68f58028f7_322_0.png)

If the text document contains two pages of text, here is source code of using the FixedDocument class of loading the Log file name DocumentsInWPF.log which store in bin/Debug folder.

### FixedDocument class – C# Code

```csharp
private void ShowLogDocument (string fileName)
{
    // Initializes FixedDocument object
    FixedDocument fixedDocument = new FixedDocument ();
    fixedDocument.DocumentPaginator.PageSize
    = new Size (900, 1200);
    List<string> content = GetLogContent (fileName);
    for (int i = 0; i < content.Count (); i++)
    {
        PageContent pageContent = new PageContent ();
        FixedPage fixedPage = new FixedPage ();
        TextBlock textBlock = new TextBlock ();
        fixedPage.Width = fixedDocument.DocumentPaginator.PageSize.Width - 50;
        fixedPage.Height = fixedDocument.DocumentPaginator.PageSize.Height;

        textBlock.TextWrapping = TextWrapping.Wrap;
        textBlock.Width = fixedPage.Width - 100;

        textBlock.Margin = new Thickness (50);
        textBlock.Text = content[i];
        fixedPage.Children.Add (textBlock);
        ((System.Windows.Markup.IAddChild)pageContent).AddChild(fixedPage);
        fixedDocument.Pages.Add(pageContent);
    }
    // Bind FixedDocument object into Document Viewer
    documentViewer.Document = fixedDocument;
}
```

In the output, you can see that the window is displayed and the text now are displayed two pages on it.

![](img/f685298421d5753c51fd9d68f58028f7_323_0.png)

Notice that you can see the GetLogContent method is called in ShowLogDocument method as follows.

### GetLogContent method – C# Code

```csharp
private List<string> GetLogContent (string filePath)
{
    List<string> content = new List<string>();
    try
    {
        int i = 0;
        System.IO.StreamReader reader = new System.IO.StreamReader (filePath);

        string lines = "";
        string line = reader.ReadLine ();
        while (line != null)
        {
            i++;
            if (i == 45)
            {
                content.Add (lines);
                lines = "";
                i = 0;
            }
            else
                lines += line + "\r\n";
            line = reader.ReadLine ();
        }
        if (i > 0)
        {
            content.Add (lines);
        }
    }
    catch (Exception ex)
    {
        content.Add (ex.Message);
    }
    return content;
}
```

> Note: It is really bad solution if you use FixedDocument class for loading Text file instead of using FlowDocument class.

## 2. What is FlowDocument?

Hosts and formats flow content with advanced document features, such as pagination and columns.

FlowDocument enforces a strong content model for child content. Top-level child elements contained in a FlowDocument must be derived from Block.

> Note: The links below are provided for further information of FlowDocument class definition: https://docs.microsoft.com/en-us/dotnet/api/system.windows.documents.flowdocument?view=netframework-4.7.2

### 2.1. FlowDocumentReader Control

By using FlowDocument class, you can read Text file and display its content on FlowDocumentReader control. Here is example for using FlowDocument class to read DocumentsInWPF.txt file in bin/Debug folder.

| FlowDocumentReader control – C# Code |
| --- |
| private void ShowTextDocument (string fileName) |
| { |
|     Paragraph paragraph = new Paragraph (); |
|     paragraph.Inlines.Add ( |
|     System.IO.File.ReadAllText (fileName)); |
| } |

```csharp
FlowDocument document = new FlowDocument (paragraph);
documentViewer.Document = document;
}
```

Below is a screenshot of how the FlowDocument class and FlowDocumentReader control looks like.

![](img/f685298421d5753c51fd9d68f58028f7_326_0.png)

### 2.2. FlowDocumentPageViewer Control

FlowDocumentPageViewer control represents a control for viewing flow content in a fixed viewing mode that shows content one page at a time.

Similar above example, let's see how we can implement a FlowDocumentPageViewer control for displaying Text file as an example shown below.

| FlowDocumentPageViewer control - XAML Code |
|---|

```xml
<FlowDocumentPageViewer
    x:Name="documentViewer"
    HorizontalAlignment="Left"
    Margin="10,10,0,0" VerticalAlignment="Top" Height="447" Width="772" />
```

Let's look at examples of how we can implement C# code for FlowDocumentPageViewer control.

### FlowDocumentPageViewer control – C# Code

```csharp
private void ShowTextDocument (string fileName)
{
    // [Initializes the Paragraph object
    Paragraph paragraph = new Paragraph ();
    // [Read file content and assign to paragraph object
    paragraph.Inlines.Add (
        System.IO.File.ReadAllText (fileName));
    // [Assign paragraph object into FlowDocument object
    FlowDocument document = new FlowDocument (paragraph);
    // [Assign FlowDocument object into document viewer control
    documentViewer.Document = document;
}
```

If the above steps are followed, you will get the below output in Visual Studio.

![](img/f685298421d5753c51fd9d68f58028f7_328_0.png)

### 2.3. FlowDocumentScrollViewer Control

FlowDocumentScrollViewer control provides a control for viewing flow content in a continuous scrolling mode. Let's see how we can implement a FlowDocumentScrollViewer control for displaying Text file as an example shown below.

### FlowDocumentScrollViewer control - XAML Code

```xml
<FlowDocumentScrollViewer
    x:Name="DocumentViewer"
    HorizontalAlignment="Left"
    Margin="10,10,0,0" VerticalAlignment="Top" Height="447" Width="772"/>
```

Let's look at examples of how we can implement C# code for FlowDocumentScrollViewer control.

### FlowDocumentScrollViewer control – C# Code

```csharp
private void ShowTextDocument (string fileName)
```
