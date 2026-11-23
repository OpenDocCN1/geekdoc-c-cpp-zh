```
</Button.Template>
</Button>
</Canvas>
```

# code snippet PrintingDemo/MainWindow.xaml

In the OnPrint() handler the print job can be started by invoking the PrintVisual() method of the PrintDialog. PrintVisual() accepts any object that derives from the base class Visual:

```
private void OnPrint(object sender, RoutedEventArgs e)
{
    PrintDialog dig = new PrintDialog();
    if ((dig.ShowDialog() == true)
        dig.PrintVisual(canvas1, "Print Demo");
}
```

# code snippet PrintingDemo/MainWindow.xaml.cs

For programmatically printing without user intervention, the PrintDialog classes from the namespace System.Printing can be used to create a print job and adjust print settings. The class LocalPrintServer gives information about print queues and returns the default PrintQueue with the default PrintQueue property. You can configure the print job with a PrintTicket. PrintQueue.DefaultPrintTicket returns a default PrintTicket that is associated with the queue. The PrintQueue method GetPrintCapabilities() returns the capabilities of a printer, and depending on the capabilities you can configure the PrintTicket as shown in the following code segment. After configuration of the print ticket is complete, the static method PrintQueue.CreateXpsDocumentWriter() returns an XpsDocumentWriter object. The XpsDocumentWriter class was used previously to create an XPS document. You can also use the XpsDocumentWriter object to send a document directly to a print queue and accept any PrintTicket as the first argument, but also a PrintTicket as the second argument. If a PrintTicket is passed with the second argument, the target of the writer is the printer that is associated with the ticket and thus the writer sends the print job to the printer.

```
LocalPrintServer printServer = new LocalPrintServer();
PrintQueue queue = printServer.DefaultPrintQueue;
PrintTicket ticket = queue.DefaultPrintTicket;
PrintCapabilities capabilities = queue.GetPrintCapabilities(ticket);
if (capabilities.DuplexingCapability.Contains(
    Duplexing.TwoSidedLongEdge)
    ticket.Duplexing = Duplexing.TwoSidedLongEdge;
if (capabilities.InputBin.Contains(InputBin.AutoSelect))
    ticket.InputBin = InputBin.AutoSelect;
if (capabilities.MaxCopyCount > 3)
    ticket.CopyCount = 3;
if (capabilities.PageOrientationCapability.Contains(
    PageOrientation.Landscape))
    ticket.PageOrientation = PageOrientation.Landscape;
if (capabilities.PageMediaSizeCapability.Contains(2))
    ticket.PageMediaSize = 2;
if (capabilities.StaplingCapability.Contains(
    Stapling.StapleBottomLeft))
    ticket.Stapling = Stapling.StapleBottomLeft;
XpsDocumentWriter writer = PrintQueue.CreateXpsDocumentWriter(queue);
writer.Write(canvas1, ticket);
```