
Once the filename has been specified, the process is almost identical to the Open process; a FileStream object is created and used to create a StreamWriter object that writes the contents of the Text property to the file. Listing 5.5 shows the code.

### LISTING 5.5: Handling the Request for File Save

```
private void mitemFileSave_Click(object sender,
    EventArgs e)
{
    // If the user has not yet specified
    // a file name, do SaveAs.
    // Else,
    // open, write, and close the file.
    if ( strCurrentFile == string.Empty )
    {
        mitemFileSaveAs_Click(sender, e);
    }
    else
    {
        // If the file does not exist,
        // create it.
        if ( ! File.Exists(strCurrentFile) )
        {
            File.Create(strCurrentFile).Close();
        }

        // Create Writer.
        StreamWriter swrtFile =
            new StreamWriter(
            new FileStream(strCurrentFile,
            FileMode.Truncate),
            this.encodeFile);

        // Write the file.
        swrtFile.Write(this.txtInput.Text);

        // Close the file.
        swrtFile.Close();
    }
}
```

The SaveAs handler presents a SaveFileDialog object to the user. If the user enters a filename, the handler stores the filename into the Form variable and then calls the Save handler to complete the process, as shown in Listing 5.6.

### LISTING 5.6: Handling the Request for File Save As

```
private void mitemFileSaveAs_Click(object sender,
    EventArgs e)
{
    // Get the file name from the user.
    if ( fdlgSave == null )
    {
        fdlgSave = new SaveFileDialog();
    }

    switch (fdlgSave.ShowDialog())
    {
    case DialogResult.OK:
        // Save the file name.
        strCurrentFile = fdlgSave.FileName;
        // Save the file.
        mitemFileSave_Click(sender, e);
        break;
    default:
        break;
    }
}
```

So, transferring the text content of our Notepad to and from a file is a matter of using a reader or writer object wrapped around a Stream object to specify the file, designate the encoding, and transfer the text.

## 5.2.7 Binary File I/O

For the second enhancement, to allow saving and restoring the application's settings to a file, we use reader and writer objects that can handle more than just text—some of our settings are the value types System.String and System.Int32, as well as System.String. For handling this variety, BinaryReader and BinaryWriter objects are the best choice because they were designed to read and write value data types.

In the mobile world where time and space are limited, reading and writing data in binary format is often advantageous. Binary format saves space because integers, singles, doubles, and so on normally require less space in their value-typed formats than they do as text characters. For example, 1.234567E12 requires 4 bytes of storage as a System.Single but 22 bytes (11x 2) as a String. Binary format also saves time because the data does not need to be converted to and from String, nor does it need to be encoded.

Additionally, desktop programmers may find they are more likely to use binary file I/O in the .NET Compact Framework than on the desktop because .NET's binary serialization classes have not been ported to the .NET Compact Framework. Binary file I/O then becomes a mechanism for “rolling your own” serialization of property values to a file.

To keep things simple, in our example we save and restore only our font settings (Name, Size, and Style). Later in this chapter, we modify the application to use the registry instead of a file for program settings.

Several settings, such as Font.Style, are customized integers. That is, although their definition is derived from Integer, they are not truly a value data type. Some have the FlagsAttribute attribute set. Because the BinaryReader and BinaryWriter classes are designed to work with value data types, you must cast these derived integers to an integer, and because of the FlagsAttribute you will need to use an unchecked cast to do it.

## 5.2.8 Writing Binary Data

Listing 5.7 shows the code for saving the font settings to a file in binary format.

### LISTING 5.7: Saving Data in Binary Format to a File

```
private void SaveSettingsToFile()
{
    // Create the directory if it does not
    // already exist, and make it the
    // current directory.
    if ( !Directory.Exists(strDirName) )
    {
        Directory.CreateDirectory(strDirName);
    }
    Directory.SetCurrentDirectory(strDirName);

    // Create the file if it does not
    // already exist.
    if ( !File.Exists(strFileName) )
    {
        File.Create(strFileName).Close();
    }

    // Create a BinaryWriter (wrapped around a
    // FileStream wrapped around the file
    // for output using the user-specified
    // encoding.
    BinaryWriter bwrtFile =
        new BinaryWriter(
            new FileStream(strFileName,
                FileMode.OpenOrCreate,
                FileAccess.Write,
                FileShare.None),
            encodeFile);

    // Write the three fields, each of a
    // different data type.
    // Close the file.
    bwrtFile.Write(textInput.Font.Name);
    bwrtFile.Write(textInput.Font.Size);
    bwrtFile.Write((unchecked((int)textInput.Font.Style)));
    bwrtFile.Close();
}
```

The SaveSettingsToFile routine is passed the directory name and file name, plus the desired encoding. It begins by using the Directory and File classes to create the directory and the file, if they do not already exist. This code is technically superfluous, for a Stream object will soon be created and one of its constructor parameters specifies whether to “open” or to “create.” We include the superfluous code to illustrate the following points.

- The Directory and File static methods are used without instantiating an object.
- Using the File class to create a file also opens the file. A Stream object cannot be created for an already open file. Therefore, if you use the File class to create a file that you plan to subsequently access with a Stream object, you must close the file after you create it.

Once the file has been created and closed, the application creates a BinaryWriter object wrapped around a Stream object for the file. Opening a BinaryWriter object is identical to opening the StreamWriter object we used earlier in this chapter, as we showed earlier in Listing 5.5. We specify an encoding because one of the fields that we write is a string field. The encoding parameter, which defaults to UTF-8, is applied to all strings. Once the file is opened and the BinaryWriter is created, we simply write each field individually and then close the file. Each of the three write statements calls a different overload of the function, outputting a string, a single-precision floating-point number, and an integer.

## 5.2.9 Reading Binary Data

Reading binary data is a little trickier than writing it. When writing data, you do not have to pay much attention to data types of individual fields because all the methods for writing data in the BinaryWriter class are named Write. You leave it up to the compiler to find the correct overloaded method.

When reading data, however, you must pay closer attention to the data type because the BinaryReader class has 18 different methods, with the expected type as part of the method name. For example, you call ReadInt32 to read a 32-bit integer and ReadDouble to read a double-precision floating-point number. Although not an overwhelming amount of effort, it is a bit more than required when writing the binary data.

The code for our sample program that reads the application settings from a binary file appears in Listing 5.8. As illustrated in the calls to the ReadString, ReadSingle, and ReadInt32 methods, you must pay attention to the expected data types, and the expected sequence, to read binary files.

### LISTING 5.8: Reading Binary Data from a File

```
private void ReadSettingsFromFile()
{
    // Make the directory the current directory.
    Directory.SetCurrentDirectory(strDirName);

    // Create a BinaryReader (wrapped around a
    // FileStream wrapped around the file)
    // for input using the user-specified
    // encoding.
    BinaryReader brdrFile =
        new BinaryReader(
            new FileStream(strFileName,
                FileMode.OpenOrCreate,
                FileAccess.Read,
                FileShare.None),
            encodeFile);

    // Read the three fields and create the font.
    // Close the file.
    textInput.Font =
        new Font(brdrFile.ReadString(),
            brdrFile.ReadSingle(),
            (FontStyle)brdrFile.ReadInt32());
    brdrFile.Close();
}
```
