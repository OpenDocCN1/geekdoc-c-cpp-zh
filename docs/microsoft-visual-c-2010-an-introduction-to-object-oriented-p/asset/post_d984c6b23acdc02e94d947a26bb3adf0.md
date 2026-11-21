
![](img/f1b4a785ba4bd1b5fcca58e87f49466a_715_0.png)

- 3. In the IDE, double-click the View records Button to view the code.
- 4. Add the shaded statements shown in Figure 14-31. They include:
  - A using System.IO statement
  - Constants for the file delimiter character and the filename (Change the path for your file if necessary.)
  - A string into which records can be read, and an array of strings into which to separate the string read in
  - A FileStream and StreamReader to handle the input file
  - Within the viewButton_Click() method, statements to read in a line from the file and split it into three components

> If you used a different path for the Invoices.txt file in the EnterInvoices program, then change this file's path accordingly.

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.IO;
```

### Figure 14-31 Partial code for the ViewInvoices application (continues)

```
namespace ViewInvoices
{
    public partial class Form1 : Form
    {
        const char DELIM = ',';
        const string FILENAME = @"C:\\C#\\Chapter.14\\Invoices.txt";
        string recordIn;
        string[] fields;
        static FileStream file = new FileStream(FILENAME,
            FileMode.Open, FileAccess.Read);
        StreamReader reader = new StreamReader(file);
        public Form1()
        {
            InitializeComponent();
        }

        private void viewButton_Click(object sender, EventArgs e)
        {
            recordIn = reader.ReadLine();
            fields = recordIn.Split(DELIM);
            invoiceBox.Text = fields[0];
            nameBox.Text = fields[1];
            amountBox.Text = fields[2];
        }
    }
}
```

### Figure 14-31 Partial code for the ViewInvoices application

- 5. Add two Close() statements to the Dispose() method in the Form1.Designer.cs file, as shown in Figure 14-32.

```
protected override void Dispose(bool disposing)
{
    reader.Close();
    file.Close();
    if (disposing && (components != null))
    {
        components.Dispose();
    }
    base.Dispose(disposing);
}
```

### Figure 14-32 The Dispose() method for the ViewInvoices program

- 6. Save the project and then execute it. When the Form appears, click the Button to view records. You see the data for the first record you entered when you run the EnterInvoices application; your Form should look like the one in Figure 14-33. Click the Button again to display the next record.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_717_0.png)

### Figure 14-33 Typical execution of ViewInvoices program

- 7. Continue to click the Button to view each record. After you view the last record you entered, click the Button again. An unhandled exception is generated, as shown in Figure 14-34, because you attempted to read data past the end of the input file.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_717_1.png)

### Figure 14-34 Error message window displayed after user attempts to read past the end of the file

- 8. Click the Details button in the UnhandledException window to view details of the error. Figure 14-35 shows that a System.NullReferenceException was thrown and not handled.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_718_0.png)

### Figure 14-35 Details displayed by unhandled exception window

- 9. Click Quit to close the unhandled exception window.

- 10. To remedy the unhandled NullReferenceException problem, you could take any number of actions. Depending on the application, you might want to do one or more of the following:
  - Display a message.
  - Disallow any more button clicks.
  - End the program.
  - Reposition the file pointer to the file's beginning so the user can view the records again.

For this example, you will take the first two actions: display a message and disallow further button clicks. Return to Visual Studio and locate the code for the viewButton_Click() method. Add a try...catch block, as shown in Figure 14-36. Place all the record-handling code in a try block, and if a NullReferenceException is thrown, change the Text in label1 and disable the View records Button.

```
private void viewButton_Click(object sender, EventArgs e)
{
    try
    {
        recordIn = reader.ReadLine();
        fields = recordIn.Split(DELIM);
        invoiceBox.Text = fields[0];
        nameBox.Text = fields[1];
        amountBox.Text = fields[2];
    }
}
```

### Figure 14-36 The viewButton_Click() method modified to handle an exception (continues)

```
catch (NullReferenceException)
{
    label1.Text = "You have viewed\nall the records";
    viewButton1.Enabled = false;
}
```

### Figure 14-36 The viewButton_Click() method modified to handle an exception

- 11. Save the project and then execute it. This time, after you have viewed all the available records, the last record remains on the Form, an appropriate message is displayed, and the button is disabled, as shown in Figure 14-37.

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_719_0.png)

### Figure 14-37 ViewInvoices Form after user has viewed last record

- 12. Dismiss the Form. Close Visual Studio.

## Chapter Summary

- Computer memory or random access memory (RAM) is temporary and volatile. Permanent storage is nonvolatile. A computer file is a collection of information stored on a nonvolatile, permanent storage device in a computer system. When you store data in a computer file on a persistent storage device, you write to the file. When you copy data from a file on a storage device into RAM, you read from the file. Computer users organize their files into folders or directories. The File class contains methods that allow you to access information about files. The Directory class provides you with information about directories or folders.

- A character can be any one of the letters, numbers, or other special symbols (such as punctuation marks) that comprise data. A field is a group of characters that has some meaning. Fields are grouped together to form records. A record is a collection of fields that contain data about an entity. Records are grouped to create files. A data file is a sequential access file when each record is read in order of its position in the file. Usually, the records are stored in order based on the value in some field. Before an application can use a data file, it must open the file by creating an object and associating a stream of bytes with that object. When you close a file, it is no longer available to your application.

- Bytes flow into and out of applications through streams. When you use the Console class, you have access to several standard streams: Console.In, Console.Out, and Console.Error. When you read from or write to a file, you use a file processing class instead of Console. Many file processing classes are available in C#, including StreamReader for text input from a file, StreamWriter for text output to a file, and FileStream for both input and output. The FileStream class has 15 overloaded constructors.

- You can use a StreamWriter object to write objects to a file using the WriteLine() method. Fields should be separated by a delimiter, which is a character used to specify the boundary between data items in text files. Data can be read from a file using a StreamReader object and the ReadLine() method. If the value of the returned string from ReadLine() is null, then no more data exists in the file. After a record (line of data) is read in, the String class Split() method can be used to separate the data fields into an array of strings.

- When you read data from a sequential file, subsequent records are read in order because a file's position pointer holds the byte number of the next byte to be read. To reread a file, you could close it and reopen it, or you can just reposition the file pointer using the Seek() method and the SeekOrigin enumeration.

- Serialization is the process of converting objects into streams of bytes. Deserialization is the reverse process; it converts streams of bytes back into objects. To create a class that can be serialized, you mark it with the [Serializable] attribute. A serializable object can be written to or read from a data file with a single statement.
