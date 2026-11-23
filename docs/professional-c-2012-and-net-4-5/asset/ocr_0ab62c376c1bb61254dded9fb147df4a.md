```
{
    string filePath = Path.Combine(currentFolderPath,
        textBoxFileName.Text);
    string query = "Really copy the file\n" + fileName + " into \"To *\n" + textBoxNewPath.Text + "?";
    if [MessageBox.Show(query,
        "Copy File?", MessageBoxButtons.YesNo) == DialogResult.Yes)
    {
        File.Copy(filePath, textBoxNewPath.Text);
        DisplayFolderList(currentFolderPath);
    }
}
catch(Exception ex)
{
    MessageBox.Show("Unable to copy file. The following exception\n" + " occurred:\n" + ex.Message, "Failed");
}
}
```

You are not quite done. You also need to ensure that the new buttons and text box are enabled and disabled at the appropriate times. To enable them when you are displaying the contents of a file, add the following code to DisplayFileInfo:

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

You also need to make one change to DisplayFolderList:

```
protected void DisplayFolderList(string folderFullName)
{
    DirectoryInfo theFolder = new DirectoryInfo(folderFullName);
    if (theFolder.Exists)
    {
        throw new DirectoryNotFoundException("Folder not found: " + folderFullName);
    }
    ClearAllFields();
    DisableMoveButtons();
    textBoxFolder.Text = theFolder.FullName;
    currentFolderPath = theFolder.FullName;
    // list all subfolders in folder
}
```