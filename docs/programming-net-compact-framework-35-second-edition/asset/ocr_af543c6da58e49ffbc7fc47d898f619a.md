# LISTING 5.6: Handling the Request for File Save As

```
private void mitmFileSaveAs_Click(object sender,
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
        mitmFileSave_Click(sender, e);
        break;
    default:
        break;
    }
}
```

So, transferring the text content of our Notepad to and from a file is a matter of using a reader or writer object wrapped around a Stream object to specify the file, designate the encoding, and transfer the text.

# 5.2.7 Binary File I/O

For the second enhancement, to allow saving and restoring the application's settings to a file, we use reader and writer objects that can handle more than just text—some of our settings are the value types System.Single and System.Int32, as well as System.String. For handling this variety, BinaryReader and BinaryWriter objects are the best choice because they were designed to read and write value data types.

In the mobile world where time and space are limited, reading and writing data in binary format is often advantageous. Binary format saves space because integers, singles, doubles, and so on normally require less space in their value-typed formats than they do as text characters. For example, 1.234567E12 requires 4 bytes of storage as a System.Single but 22 bytes (11 x 2) as a System.String. Binary format also saves time because the data does not need to be converted to and from String, nor does it need to be encoded.