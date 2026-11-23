An XPS file requires a specific structure in the zipped document that is defined by the XML Paper Specifications (which you can download from http://www.microsoft.com/windowsxp/xpsspec.asp.mspx). The structure is based on the Open Packaging Convention (OPC) that Word documents (OOXML or Office Open XML) are based on as well. Within such a file you can find different folders for metadata, resources (such as fonts and pictures), and the document itself. Within the document folder of an XPS document is the XAML code representing the XPS subset of XAML.

To create an XPS document, you use the XpsDocument class from the namespace System.Windows.Xps .Packaging. To use this class, you need to reference the assembly ReachFramework as well. With this class you can add a thumbnail (AddThumbnail) and fixed document sequences (AddFixedDocumentSequence) to the document, as well as digitally sign the document. A fixed document sequence is written by using the interface XpsFixedDocumentSequenceWriter, which in turn uses an XpsFixedDocumentWriter to write the document within the sequence.

If a FixedDocument already exists, there’s an easier way to write the XPS document. Instead of adding every resource and every document page, you can use the class XpsDocumentWriter from the namespace System .Windows.Xps. For this class the assembly System.Printing must be referenced.

With the following code snippet you can see the handler to create the XPS document. First, a filename for the menu plan is created uses a week number in addition to the name menuplan. The week number is calculated with the help of the GregorianCalendar class. Then the SaveFileDialog is opened to enable the user overwrite the created filename and select the directory where the file should be stored. The SaveFileDialog class is defined in the namespace Microsoft.Win32 and wraps the native file dialog. Then a new XpsDocument is created whose filename is passed to the constructor. Recall that the XPS file uses a .zip format to compress the content. With the CompressionOption you can specify whether the compression should be optimized for time or space.

Next, an XpsDocumentWriter is created with the help of the static method XpsDocument.CreateXpsDocumentWriter. The Write method of the XpsDocumentWriter is overloaded to accept different content or content parts to write the document. Examples of acceptable options with the Write method are FixedDocumentSequence, FixedDocument, FixedPage, string, and a DocumentPaginator. In the sample code, only the fixedDocument that was created earlier is passed:

```
private void OnCreateXps(object sender, RoutedEventArgs e)
{
    var c = new GregorianCalendar();
    int weekNumber = c.GetWeekOfYear(DateTime.Now,
    CalendarWeekRule.FirstFullWeek, DayOfWeek.Monday);
    string fileName = string.Format("menuplan{0}", weekNumber);
    var dlg = new SaveFileDialog
    {
        FileName = fileName,
        DefaultExt = ".xps",
        Filter = "XPS Documents|*.xps|All Files|*.*",
        AddExtension = true
    };
    if (dlg.ShowDialog() == true)
    {
        var doc = new XpsDocument(dlg.FileName, FileAccess.Write,
        CompressionOption.Fast);
        XpsDocumentWriter writer = XpsDocument.CreateXpsDocumentWriter(doc);
        writer.Write(fixedDocument);
        doc.Close();
    }
}
```

By running the application to store the XPS document, you can view the document with an XPS viewer, as shown in Figure 37-14.