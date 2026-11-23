```
doc.PageSetup.PaperSize = WdPaperSize.wdPaperA4;
try
{
    // Save Word document to Xps Document
    doc.SaveAs(xpsDocumentName, WdSaveFormat.wdFormatXPS);
    wordApplication = null;
    XpsDocument xpsDoc = new XpsDocument (xpsDocumentName,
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

In above example, I have used one library of Microsoft.Office.Interop.Word.Application and here is steps to add it to project.

![](bbox=[0.16, 0.58, 0.87, 0.83])

Once you add the Microsoft.Office.Interop.Word.Application to the project, you can see the library embedded in the Solution Explorer as shown below.