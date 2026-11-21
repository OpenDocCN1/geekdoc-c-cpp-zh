# The exception classes for file I/O

| Class | Description |
|---|---|
| IOException | The base class for exceptions that are thrown during the processing of a stream, file, or directory. |
| DirectoryNotFoundException | Occurs when part of a directory or file path can't be found. |
| FileNotFoundException | Occurs when a file can't be found. |
| EndOfStreamException | Occurs when an application attempts to read beyond the end of a stream. |

# Code that uses exception classes

```
String^ dirPath = "C:\\C++ 2008\\Files\\";
String^ filePath = dirPath + "Products.txt";
FileStream^ fs = nullptr;
try
{
    fs = gcnew FileStream(filePath, FileMode::Open);
    // code that uses the file stream
}
// catch and write data from the file
catch(FileNotFoundException^)
{
    MessageBox::Show(filePath + " not found.", "File Not Found");
}
catch(DirectoryNotFoundException^)
{
    MessageBox::Show(dirPath + " not found.", "Directory Not Found");
}
catch(IOException^ ex)
{
    MessageBox::Show(ex->Message, "IOException");
}
finally
{
    if (fs != nullptr)
    fs->Close();
}
```

# Description

+   - To catch any I/O exception, you can use the IOException class.
+   - To catch specific I/O exceptions, you can use the exception classes that inherit the IOException class such as the three shown in this figure.