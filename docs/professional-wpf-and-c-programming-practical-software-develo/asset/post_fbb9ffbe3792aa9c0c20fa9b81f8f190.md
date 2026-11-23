
// Cast sender argument to ListView object
System.Windows.Controls.ListView listView
= sender as System.Windows.Controls.ListView;
// Return true if ListView object is contained more than ListViewItem
enableExecute = listView.Items.Count > 0;
}
return enableExecute;
}

For Execute method, you need to implement arguments and body as in the following.

### CanExecute method – C# Code

```csharp
public bool CanExecute(object sender)
{
    if (sender != null)
    {
        // Cast the sender argument to ListView control
        System.Windows.Controls.ListView listView
        = sender as System.Windows.Controls.ListView;
        // Get the list of employees from ListView control
        List<Employee> employees = (List<Employee>)
        listView.ItemsSource;
        // Initializes the Reporting object and
        // call GenerateReport method
        Reporting reporting = new Reporting();
        reporting.GenerateReport(employees);
    }
}
```

The CanExecuteChanged event would be raised when the status of CanExecute changes. So, you should write the following code.

### CanExecuteChanged method – C# Code

```csharp
public event EventHandler CanExecuteChanged
{
    add { CommandManager.RequerySuggested += value; }
    remove { CommandManager.RequerySuggested -= value; }
}
```

## 4.2. ExportCommand Resources

Once an ICommand instance is completed successfully, you need to give it to a control and control knows what to do with it based on a key.

Here is the following example shows how to register ExportCommand in the main window’s resources.

### Resources - XAML Code

```xaml
<Window.Resources>
    <local:ExportCommand x:Key="Export" />
</Window.Resources>
```

Now, you can point a Button or MenuItem at any ICommand with the Command property

Here is an example shows code that uses above Export instance for Export button control by specifying the StaticResource.

### Export button - XAML Code

```xaml
<Button
    x:Name="buttonExport"
    Command="{StaticResource Export}"
    CommandParameter="{Binding ElementName=listViewData, Path=.}"
    Content="Export" HorizontalAlignment="Left"
    Margin="361,466,0,0" VerticalAlignment="Top"
    Width="76" Height="34"
/>
```

As mentioned for sender argument in Execute and CanExecute methods, you need to pass parameter, and ElementName attribute is the target control is listViewData and Path attribute is dot (.) symbol is represented for ListView control.

Notice that you can use Items collection, SelectedItem object or Items.Count number as parameter.

The next chapter takes a more detailed look at how to export data to Pdf or Xps format, you can modify the GenerateReport method that demonstrates the process for creating and exporting data to Xps document.

## Chapter 14: Documents and Reporting

XPS format was designed as a replacement for the Enhanced Metafile (.EMF) format. It is similar to the PDF format but is based on XML.

In Windows environment, XPS files can be created in Windows by selecting the "Microsoft XPS Document Writer" as the printer when printing a document.

WPF has been offering a wide range of document features that enable the creation of high-fidelity content that is designed to be more easily accessed and read than in previous generations of Windows.

> Note: The links below are provided for further information of Document definition: https://docs.microsoft.com/en-us/dotnet/framework/wpf/advanced/documents-in-wpf

WPF also provides integrated services for document display, packaging, and security. WPF divides documents into two broad categories based on their intended use; these document categories are termed "fixed documents" and "flow documents."

The .NET Framework provides a set of pre-built controls that simplify using fixed documents, flow documents, and general text within your application.

To use fixed documents, flow documents classes, you need to Add Reference and in the Add Reference dialog box, choose ReachFramework as follows.

![](img/f685298421d5753c51fd9d68f58028f7_310_0.png)

### 1. What is FixedDocument?

The Fixed documents are intended for applications that require a precise (exactly) "what you see is what you get" presentation, independent of the display or printer hardware used such as XPS, PDF or Word documents.

### 1.1. DocumentViewer Control

The DocumentViewer control provides an intuitive user interface that provides built-in support for common operations including print output, copy to clipboard, zoom, and text search features.

![](img/f685298421d5753c51fd9d68f58028f7_311_0.png)

The control provides access to pages of content through a familiar scrolling mechanism. To use DocumentViewer control, you can create a new WPF application named WpfAppFixedDocument, then add DocumentViewer control to MainWindow, the UI looks like.

![](img/f685298421d5753c51fd9d68f58028f7_312_0.png)

DocumentViewer is designed to display content in a read-only manner; editing or modification of content is not available and is not supported.

Here is DocumentViewer control's XAML code looks like example below.

### DocumentViewer control - XAML Code

```xaml
<DocumentViewer
    x:Name="documentViewer"
    HorizontalAlignment="Left"
    Margin="10,10,0,0" VerticalAlignment="Top"
    Height="300"/>
```

Add Button control and use an OpenFileDialog to browse a file, get its name and load its content into a DocumentViewer control.

### Use Win32 library - C# Code

```csharp
Microsoft.Win32.OpenFileDialog openFileDialog = new
Microsoft.Win32.OpenFileDialog();
openFileDialog.Filter =
"XPS files (*.xps)|*.xps|PDF files (*.pdf)|*.pdf";
// Launch OpenFileDialog by default folder is bin\debug\
openFileDialog.InitialDirectory =
Environment.CurrentDirectory;
// Calling ShowDialog method
Nullable<bool> result = openFileDialog.ShowDialog();
if (result == true)
{
    // Get the selected file name
    ShowDocument(openFileDialog.FileName);
}
```

Note: For WPF, you will find standard dialogs for both opening and saving files in the Microsoft.Win32 namespace.

### 1.2. XpsDocument Class

An XML Paper Specification (XPS) document is a document format you can use to view, save, share, digitally sign, and protect your document's content. You can create XPS file by “Save as type” in Microsoft office.

![](img/f685298421d5753c51fd9d68f58028f7_314_0.png)

An XPS document is like an electronic sheet of paper: You can't change the content on a piece of paper after you print it, and you can't edit the contents of an XPS document after you save it in the XPS format.

Let's see what the code for that requires.

### XpsDocument class – C# Code

```csharp
private void ShowXpsDocument(string fileName)
{
    //Initializes the XpsDocument object
    XpsDocument xpsDocument = new XpsDocument(fileName,
    System.IO.FileAccess.Read);
    // Call GetFixedDocumentSequence method to bind Xps document
    documentViewer.Document =
    xpsDocument.GetFixedDocumentSequence();
}
```

Now, if you run the application and browse a Xps file such as DocumentsInWPF.xps looks like

![](img/f685298421d5753c51fd9d68f58028f7_315_0.png)

The output looks like.

![](img/f685298421d5753c51fd9d68f58028f7_315_1.png)

You can see two pages on screen by clicking on “Two Pages” button on tool bar or press Ctrl+4.

![](img/f685298421d5753c51fd9d68f58028f7_316_0.png)

### 1.3. Word Document File

You also can load and print the word document by converting to Xps document as example below.

### Convert Word Document – C# Code

```csharp
private XpsDocument ConvertWordToXps(string wordFileName, string
xpsDocumentName)
{
    // [Initializes the Word.Application
    object paramMissing = Type.Missing;
    Microsoft.Office.Interop.Word.Application
    wordApplication = new
    Microsoft.Office.Interop.Word.Application();
    wordApplication.Documents.Add(wordFileName);
    Document doc = wordApplication.ActiveDocument;
    doc.PageSetup.PaperSize = WdPaperSize.wdPaperA4;
    try
    {
        // Save Word document to Xps Document
        doc.SaveAs(xpsDocumentName, WdSaveFormat.wdFormatXPS);
        wordApplication = null;
        XpsDocument xpsDoc = new XpsDocument(xpsDocumentName,
        System.IO.FileAccess.Read);
        return xpsDoc;
    }
    catch (Exception ex)
    {
        string errorMessage = ex.Message;
    }
    return null;
}
```

In the above example, I have used one library of Microsoft.Office.Interop.Word.Application and here are steps to add it to project.

![](img/f685298421d5753c51fd9d68f58028f7_317_0.png)

Once you add the Microsoft.Office.Interop.Word.Application to the project, you can see the library embedded in the Solution Explorer as shown below.
