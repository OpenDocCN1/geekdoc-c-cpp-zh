This example uses the simpler mask-based filtering and populates an internal string list. The elements of this string list are then copied to the user interface after removing the full path, keeping only the file name. As you call the GetDirectories method you get only the sub-folders, but not the current one. This is why the program searches in the current folder first and then looks into each sub-folder:

```
procedure TFormIOFiles.btnPasFilesClick(Sender: TObject);
var
  pathList, filesList: TStringDynArray;
  strPath, strFile: string;
begin
  if TDirectory.Exists (edBaseFolder.Text) then
  begin
    // clean up
    ListBox1.Items.Clear;

    // search in the given folder
    filesList := TDirectory.GetFiles (edBaseFolder.Text, '*.pas');
    for strFile in filesList do
      sFilesList.Add(strFile);

    // search in all subfolders
    pathList := TDirectory.GetDirectories(edBaseFolder.Text,
      TSearchOption.soAllDirectories, nil);
    for strPath in pathList do
    Begin
      filesList := TDirectory.GetFiles (strPath, '*.pas');
      for strFile in filesList do
        sFilesList.Add(strFile);
    end;

    // now copy the file names only (no path) to a listbox
    for strFile in sFilesList do
      ListBox1.Items.Add (TPath.GetFileName(strFile));
  end;
end;
```

In the final lines, the GetFileName function of TPath is used to extract the file name from the full path of the file. The TPath record has a few other interesting methods, including a GetTempFileName, a GetRandomFileName, a method for merging paths, a few to check if they are valid or contain illegal characters, and much more.

# Introducing Streams

If the IOUtils unit is for finding and manipulating files, when you want to read or write a file (or any other similar sequential access data structure) you can use the TStream class and its many descendant classes. The TStream abstract class has just a few properties (size and Position) along with the basic interface all stream classes