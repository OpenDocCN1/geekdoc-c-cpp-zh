```
catch (Exception ex)
{
    content.Add (ex.Message);
}
return content;
}
```

> Note: It is really bad solution if you use FixedDocument class for loading Text file instead of using FlowDocument class.

# ## 2. What is FlowDocument?

Hosts and formats flow content with advanced document features, such as pagination and columns.

FlowDocument enforces a strong content model for child content. Top-level child elements contained in a FlowDocument must be derived from Block.

> Note: The links below are provided for further information of FlowDocument class definition: https://docs.microsoft.com/en-us/dotnet/api/system.windows.documents.flowdocument?view=netframework-4.7.2

# ## 2.1. FlowDocumentReader Control

By using FlowDocument class, you can read Text file and display its content on FlowDocumentReader control. Here is example for using FlowDocument class to read DocumentsInWPF.txt file in bin/Debug folder.

| FlowDocumentReader control – C# Code |
| --- |
| private void ShowTextDocument (string fileName) |
| { |
|     Paragraph paragraph = new Paragraph (); |
|     paragraph.Inlines.Add ( |
|     System.IO.File.ReadAllText (fileName)); |
| } |