
```
string query = "Really move the file\n" + filePath + " into "
    + textBoxNewPath.Text + "?";
if (MessageBox.Show(query,
    "Move File?", MessageBoxButtons.YesNo) == DialogResult.Yes)
{
    File.Move(filePath, textBoxNewPath.Text);
    DisplayFolderList(currentFolderPath);
}
catch(Exception ex)
{
    MessageBox.Show("Unable to move file. The following exception"
        + " occurred:\n" + ex.Message, "Failed");
}
```

```
protected void OnCopyButtonClick(object sender, EventArgs e)
{
    try
    {
        string filePath = Path.Combine(currentFolderPath,
            textBoxFileName.Text);
        string query = "Really copy the file\n" + filePath + " into "
            + textBoxNewPath.Text + "?";
        if (MessageBox.Show(query,
            "Copy File?", MessageBoxButtons.YesNo) == DialogResult.Yes)
        {
            File.Copy(filePath, textBoxNewPath.Text);
            DisplayFolderList(currentFolderPath);
        }
    }
    catch(Exception ex)
    {
        MessageBox.Show("Unable to copy file. The following exception"
            + " occurred:\n" + ex.Message, "Failed");
    }
}
```

code download FilePropertiesAndMovement.sln

You are not quite done. You also need to make sure that the new buttons and text box are enabled and disabled at the appropriate times. To enable them when you are displaying the contents of a file, you add the following code to DisplayFileInfo():

```
protected void DisplayFileInfo(string fileFullName)
{
    FileInfo theFile = new FileInfo(fileFullName);
    if (theFile.Exists)
    {
        throw new FileNotFoundException("File not found: " + fileFullName);
    }
    textBoxFileName.Text = theFile.Name;
    textBoxCreationTime.Text = theFile.CreationTime.ToLongTimeString();
    textBoxLastAccessTime.Text = theFile.LastAccessTime.ToLongDateString();
    textBoxLastWriteTime.Text = theFile.LastWriteTime.ToLongDateString();
    textBoxFileSize.Text = theFile.Length.ToString() + " bytes";
    // enable move, copy, delete buttons
    textBoxNewPath.Text = theFile.FullName;
    textBoxNewPath.Enabled = true;
    buttonCopyTo.Enabled = true;
    buttonDelete.Enabled = true;
    buttonMoveTo.Enabled = true;
}
```

code download FilePropertiesAndMovement.sln

### You also need to make one change to DisplayFolderList:

```
protected void DisplayFolderList(string folderFullName)
{
    DirectoryInfo theFolder = new DirectoryInfo(folderFullName);

    if (!theFolder.Exists)
    {
        throw new DirectoryNotFoundException("Folder not found: " + folderFullName);
    }

    ClearAllFields();
    DisableMoveFeatures();
    textBoxFolder.Text = theFolder.FullName;
    currentFolderPath = theFolder.FullName;

    // list all subfolders in folder
    foreach (DirectoryInfo nextFolder in theFolder.GetDirectories())
    {
        listBoxFolders.Items.Add(nextFolder.Name);
    }

    // list all files in folder
    foreach (FileInfo nextFile in theFolder.GetFiles())
    {
        listBoxFiles.Items.Add(nextFile.Name);
    }
}
```

code download FilePropertiesAndMovement.sln

DisableMoveFeatures is a small utility function that disables the new controls:

```
void DisableMoveFeatures()
{
    textBoxNewPath.Text = "";
    textBoxNewPath.Enabled = false;
    buttonNewPath.Enabled = false;
    buttonDelete.Enabled = false;
    buttonMoveTo.Enabled = false;
}
```

code download FilePropertiesAndMovement.sln

You also need to add extra code to ClearAllFields() to clear the extra text box:

```
protected void ClearAllFields()
{
    listBoxFolders.Items.Clear();
    listBoxFiles.Items.Clear();
    textBoxFolder.Text = "";
    textBoxFileName.Text = "";
    textBoxCreationTime.Text = "";
    textBoxLastAccessTime.Text = "";
    textBoxLastWriteTime.Text = "";
    textBoxFileSize.Text = "";
    textBoxNewPath.Text = "";
}
```

code download FilePropertiesAndMovement.sln

The next section takes a look at reading and writing to files.

## READING AND WRITING TO FILES

Reading and writing to files is in principle very simple; however, it is not done through the DirectoryInfo or FileInfo objects. Instead, using the .NET Framework 4, you can do it through the File object. Later in this chapter, you see how to accomplish this using a number of other classes that represent a generic concept called a stream.

Before .NET Framework 2.0, it took a bit of wrangling to read and write to files. It was possible using the available classes from the framework, but it was not that straightforward. The .NET Framework 2.0 has expanded the File class to make it as simple as just one line of code to read or write to a file. This same functionality is also available in .NET Framework 4.

### Reading a File

For an example of reading a file, create a Windows Forms application that contains a regular text box, a button, and a multiline text box. In the end, your form should appear similar to Figure 29-6.

![](img/70ec1e507fa16a933b9a183760a019c9_845_0.png)

FIGURE 29-6

The idea of this form is that the end user will enter the path of a specific file in the first text box and click the Read button. From there, the application will read the specified file and display the file's contents in the multiline text box. This is illustrated in the following code example:

```
using System;
using System.IO;
using System.Windows.Forms;

namespace ReadingFiles
{
    public partial class Form1: Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void button1_Click(object sender, EventArgs e)
        {
            textBox2.Text = File.ReadAllText(textBox1.Text);
        }
    }
}
```

code download ReadingFiles.sln

In building this example, the first step is to add the using statement to bring in the System.IO namespace. From there, simply use the button1_Click event for the Read button on the form to populate the text box with what comes back from the file. You can now access the file's contents by using the File.ReadAllText() method. As you can see, you can read files with a single statement. The ReadAllText() method opens the specified file, reads the contents, and then closes the file. The return value of the ReadAllText() method is a string containing the entire contents of the file specified. The result would be something similar to what is shown in Figure 29-7.

![](img/70ec1e507fa16a933b9a183760a019c9_846_0.png)

### FIGURE 29-7

The File.ReadAllText() signature shown in the preceding example is of the following construction:

```
File.ReadAllText(FilePath);
```

The other option is to also specify the encoding of the file being read:

```
File.ReadAllText(FilePath, Encoding);
```

Using this signature allows you to specify the encoding to use when opening and reading the contents of the file. Therefore, this means that you could do something like the following:

```
File.ReadAllText(textBox1.Text, Encoding.ASCII);
```

Some of the other options for opening and working with files include using the ReadAllBytes() and the ReadAllLines() methods. The ReadAllBytes() method allows you to open a binary file and read the contents into a byte array. The ReadAllText() method shown earlier gives you the entire contents of the specified file in a single string instance. You might not be interested in this, but instead might be interested in working with what comes back from the file in a line-by-line fashion. In this case, you should use the ReadAllLines() method because it allows for this kind of functionality and will return a string array for you to work with.

### Writing to a File

Besides making reading from files an extremely simple process under the .NET Framework umbrella, the base class library has made writing to files just as easy. Just as the base class library (BCL) gives you the ReadAllText(), ReadAllLines(), and ReadAllBytes() methods to read files in a few different ways, it gives you the WriteAllText(), WriteAllBytes(), and WriteAllLines() methods to write files.

For an example of how to write to a file, use the same Windows Forms application, but use the multiline text box in the form to input data into a file. The code for the button1_Click event handler should appear as shown here:

```
private void button1_Click(object sender, EventArgs e)
{
    File.WriteAllText(textBox1.Text, textBox2.Text);
}
```

Build and start the form, type C:\Testing.txt in the first text box, type some random content in the second text box, and then click the button. Nothing will happen visually, but if you look in your root C: drive, you will see the Testing.txt file with the content you specified.

The WriteAllText() method went to the specified location, created a new text file, and provided the specified contents to the file before saving and closing the file. Not bad for just one line of code!

If you run the application again, and specify the same file (Testing.txt) but with some new content, pressing the button again will cause the application to perform the same task. This time though, the new content is not added to the previous content you specified — instead, the new content completely overwrites the previous content. In fact, WriteAllText(), WriteAllBytes(), and WriteAllLines() all override any previous files, so you must be careful when using these methods.

The WriteAllText() method in the previous example uses the following signature:

```
File.WriteAllText(FilePath, Contents)
```

You can also specify the encoding of the new file:

```
File.WriteAllText(FilePath, Contents, Encoding)
```

The WriteAllBytes() method allows you to write content to a file using a byte array, and the WriteAllLines() method allows you to write a string array to a file. An example of this is illustrated in the following event handler:

```
private void button1_Click(object sender, EventArgs e)
{
    string[] movies =
    {
        "Grease",
        "Close Encounters of the Third Kind",
        "The Day After Tomorrow"
    };
    File.WriteAllLines(@"C:\Testing.txt", movies);
}
```

Now clicking the button for such an application will give you a Testing.txt file with the following contents:
