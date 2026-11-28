# Figure 5-21 Items written with the WriteLine and Write methods

![](bbox=[0.285, 0.115, 0.765, 0.265])

In some situations, you might want to write an item to a file without a newline character immediately following it. The StreamWriter class provides the Write method for this purpose. It writes an item of data to a text file without writing a newline character. The following code sample demonstrates. The screen shown on the right in Figure 5-21 shows how the resulting file would appear in Notepad.

```
StreamWriter outputFile;
outputFile = File.CreateText("Example.txt");

outputFile.Write("One");
outputFile.Write("Two");
outputFile.Write("Three");

outputFile.Close();
```

# Handling File-Related Exceptions

Unexpected problems can potentially occur when working with files. For example, your program might not have sufficient rights to create a file when it calls the File.CreateText method, or the disk might be full when you call the StreamWriter class's WriteLine method. When unexpected errors such as these occur, an exception is thrown. To handle such exceptions, you can write a try-catch statement, with the code that performs file operations placed in the try block. Here is an example:

```
try
{
StreamWriter outputFile;
outputFile = File.CreateText("courses.txt");

outputFile.WriteLine("Intro to Computer Science");
outputFile.WriteLine("English Composition");
outputFile.WriteLine("Calculus I");
outputFile.WriteLine("Music Appreciation");

outputFile.Close();
}
catch (Exception ex)
{
// Display an error message.
MessageBox.Show(ex.Message);
}
```

In Tutorial 5-4, you will complete an application that reads input from a TextBox control and writes the input to a file.