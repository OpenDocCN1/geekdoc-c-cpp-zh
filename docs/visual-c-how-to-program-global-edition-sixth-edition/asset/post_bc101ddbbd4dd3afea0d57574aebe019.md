
// notify user if no RecordSerializables in file
MessageBox.Show("No more records in file", string.Empty,
MessageBoxButtons.OK, MessageBoxIcon.Information);
}
}
}
}

Fig. 17.10 | Reading a sequential-access file using deserialization. (Part 3 of 3).

## 17.9 Classes File and Directory

Files are organized in directories (also called folders). Classes File and Directory enable programs to manipulate files and directories on disk. Class File can determine information about files and can be used to open files for reading or writing. We discussed techniques for writing to and reading from files in previous sections.

Figure 17.11 lists several of class File’s static methods for manipulating and determining information about files. We demonstrate several of these methods in Fig. 17.13.

| static Method | Description |
| :--- | :--- |
| AppendText | Returns a StreamWriter that appends text to an existing file or creates a file if one does not exist. |
| Copy | Copies a file to a new file. |
| Create | Creates a file and returns its associated FileStream. |
| CreateText | Creates a text file and returns its associated StreamWriter. |
| Delete | Deletes the specified file. |
| Exists | Returns true if the specified file exists and false otherwise. |
| GetCreationTime | Returns a DateTime object representing when the file/directory was created. |
| GetLastAccessTime | Returns a DateTime object representing when the file/directory was last accessed. |
| GetLastWriteTime | Returns a DateTime object representing when the file/directory was last modified. |
| Move | Moves the specified file to a specified location. |
| Open | Returns a FileStream associated with the specified file and equipped with the specified read/write permissions. |
| OpenRead | Returns a read-only FileStream associated with the specified file. |
| OpenText | Returns a StreamReader associated with the specified file. |
| OpenWrite | Returns a write FileStream associated with the specified file. |

Fig. 17.11 | File class static methods (partial list).

Class Directory provides capabilities for manipulating directories. Figure 17.12 lists some of class Directory’s static methods for directory manipulation. Figure 17.13 demonstrates several of these methods, as well. The DirectoryInfo object returned by method CreateDirectory contains information about a directory. Much of the information contained in class DirectoryInfo also can be accessed via the methods of class Directory.

| static Method | Description |
| :--- | :--- |
| CreateDirectory | Creates a directory and returns its associated DirectoryInfo object. |
| Delete | Deletes the specified directory. |
| Exists | Returns true if the specified directory exists and false otherwise. |
| GetDirectories | Returns a string array containing the names of the subdirectories in the specified directory. |
| GetFiles | Returns a string array containing the names of the files in the specified directory. |
| GetCreationTime | Returns a DateTime object representing when the directory was created. |
| GetLastAccessTime | Returns a DateTime object representing when the directory was last accessed. |
| GetLastWriteTime | Returns a DateTime object representing when items were last written to the directory. |
| Move | Moves the specified directory to a specified location. |

Fig. 17.12 | Directory class static methods.

### 17.9.1 Demonstrating Classes File and Directory

Class FileTestForm (Fig. 17.13) uses File and Directory methods to access file and directory information. The form contains the inputTextBox, in which the user enters a file or directory name. For each key that the user presses while typing in the TextBox, the program calls inputTextBox_KeyDown (lines 19–76). If the user presses the Enter key (line 22), this method displays either the file’s or directory’s contents, depending on the text the user input. (If the user does not press the Enter key, this method returns without displaying any content.)

```csharp
// Fig. 17.13: FileTestForm.cs
// Using classes File and Directory.
using System;
using System.Windows.Forms;
using System.IO;

namespace FileTest
{
   // displays contents of files and directories
   public partial class FileTestForm : Form
   {
      // parameterless constructor
      public FileTestForm()
      {
         InitializeComponent();
      }

      // invoked when user presses key
      private void InputTextBox_KeyDown(object sender, KeyEventArgs e)
      {
         // determine whether user pressed Enter key
         if (e.KeyCode == Keys.Enter)
         {
            // get user-specified file or directory
            string fileName = inputTextBox.Text;

            // determine whether fileName is a file
            if (File.Exists(fileName))
            {
               // get file's creation date, modification date, etc.
               GetInformation(fileName);

               // display file contents through StreamReader
               try
               {
                  // obtain reader and file contents
                  using (var stream = new StreamReader(fileName))
                  outputTextBox.AppendText(stream.ReadToEnd());
               }
               catch (IOException)
               {
                  MessageBox.Show("Error reading from file",
                  "File Error", MessageBoxButtons.OK,
                  MessageBoxIcon.Error);
               }
            }
            // determine whether fileName is a directory
            else if (Directory.Exists(fileName))
            {
               // get directory's creation date,
               // modification date, etc.
               GetInformation(fileName);

               // obtain directory list of specified directory
               string[] directoryList =
               Directory.GetDirectories(fileName);

               outputTextBox.AppendText("Directory contents:\n");

               // output directory list contents
               foreach (var directory in directoryList)
               {
                  outputTextBox.AppendText($"{directory}\n");
               }
            }
            else
            {
               // notify user that neither file nor directory exists
               MessageBox.Show(
                  $"{inputTextBox.Text} does not exist", "File Error",
                  MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
         }
      }

      // get information on file or directory,
      // and output it to outputTextBox
      private void GetInformation(string fileName)
      {
         outputTextBox.Clear();

         // output that file or directory exists
         outputTextBox.AppendText($"{fileName} exists\n");

         // output when file or directory was created
         outputTextBox.AppendText(
            $"Created: [{File.GetCreationTime(fileName)}]\n" +
            Environment.NewLine);

         // output when file or directory was last modified
         outputTextBox.AppendText(
            $"Last modified: [{File.GetLastWriteTime(fileName)}]\n" +
            Environment.NewLine);

         // output when file or directory was last accessed
         outputTextBox.AppendText(
            $"Last accessed: [{File.GetLastAccessTime(fileName)}]\n" +
            Environment.NewLine);
      }
   }
}
```

Fig. 17.13 | Using classes File and Directory. (Part 1 of 4).

#### a) Viewing the contents of file “quotes.txt”

![](img/0bb58a0bf8cd9ce396869b1f2d921360_770_0.png)

#### b) Viewing all directories in C:\\Program Files\\

![](img/0bb58a0bf8cd9ce396869b1f2d921360_770_1.png)

#### c) User gives invalid input

![](img/0bb58a0bf8cd9ce396869b1f2d921360_771_0.png)

#### d) Error message is displayed

![](img/0bb58a0bf8cd9ce396869b1f2d921360_771_1.png)

Fig. 17.13 | Using classes File and Directory. (Part 4 of 4).

Line 28 uses File method Exists to determine whether the user-specified text is the name of an existing file. If so, line 31 invokes private method GetInformation (lines 80–101), which calls File methods GetCreationTime (line 89), GetLastWriteTime (line 94) and GetLastAccessTime (line 99) to access file information. When method GetInformation returns, line 37 instantiates a StreamReader for reading text from the file. The StreamReader constructor takes as an argument a string containing the name and path of the file to open. Line 39 calls StreamReader method ReadToEnd to read the entire contents of the file as a string, then appends the string to outputTextBox. Once the file has been read, the using block disposes of the corresponding object, which closes the file.

If line 28 determines that the user-specified text is not a file, line 50 determines whether it’s a directory using Directory method Exists. If the user specified an existing directory, line 54 invokes method GetInformation to access the directory information. Lines 57–58 call Directory method GetDirectories to obtain a string array containing the names of the subdirectories in the specified directory. Lines 63–66 display each element in the string array. Note that, if line 50 determines that the user-specified text is not a directory name, lines 71–73 notify the user that the name the user entered does not exist as a file or directory.

### 17.9.2 Searching Directories with LINQ

We now consider another example that uses file- and directory-manipulation capabilities. Class LINQToFileDirectoryForm (Fig. 17.14) uses LINQ with classes File, Path and Directory to report the number of files of each file type that exist in the specified directory path. The program also serves as a “clean-up” utility—when it finds a file that has the .bak filename extension (i.e., a backup file), the program displays a MessageBox asking the user whether that file should be removed, then responds appropriately to the user’s input. This example also uses LINQ to Objects to help delete the backup files.

When the user clicks Search Directory, the program invokes searchButton_Click (lines 23–62), which searches recursively through the directory path specified by the user. If the user inputs text in the TextBox, line 27 calls Directory method Exists to determine whether that text is a valid directory. If it’s not, lines 30–31 notify the user of the error.
