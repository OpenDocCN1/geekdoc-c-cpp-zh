there. You can find out whether the object exists and is of the appropriate type by checking the Exists property, which is implemented by both of these classes:

```
FileInfo test = new FileInfo(@"C:\Windows\");
Console.WriteLine(test.Exists.ToString());
```

Note that for this property to return true, the corresponding file system object must be of the appropriate type. In other words, if you instantiate a FileInfo object, supplying the path of a folder, or you instantiate a DirectoryInfo object, giving it the path of a file, Exists will have the value false. Most of the properties and methods of these objects return a value if possible— they won't necessarily throw an exception just because the wrong type of object has been called, unless they are asked to do something that is impossible. For example, the preceding code snippet might first display false (because C:\Windows is a folder, but it still displays the time the folder was created because a folder has information. However, if you tried to open the folder as if it were a file, using the FileInfo.Open method, you'd get an exception.

After you have established whether the corresponding file system object exists, you can (if you are using the FileInfo or DirectoryInfo class) find out information about it using the properties in the following table:

| PROPERTY | DESCRIPTION |
|---|---|
| CreationTime | Indicates when the file or folder was created |
| DirectoryName (FileInfo only) | Full pathname of the containing folder |
| Parent (DirectoryInfo only) | The parent directory of a specified subdirectory |
| Exists | Specifies whether a file or folder exists |
| Extension | Extension of the file; it returns blank for folders |
| FullName | Full pathname of the file or folder |
| LastAccessTime | Indicates when the file or folder was last accessed |
| LastWriteTime | Indicates when the file or folder was last modified |
| Name | Name of the file or folder |
| Root (DirectoryInfo only) | The root portion of the path |
| Length (FileInfo only) | Size of the file, in bytes |

You can also perform actions on the file system object using the methods in the following table:

| METHOD | DESCRIPTION |
|---|---|
| Create() | Creates a folder or empty file of the given name. For a FileInfo this also returns a stream object to let you write to the file. (Streams are covered later in this chapter.) |
| Delete() | Deletes the file or folder. For folders, there is an option for the Delete to be recursive. |
| MoveTo() | Moves and/or renames the file or folder. |
| CopyTo() | (FileInfo only) Copies the file. Note that there is no copy method for folders. If you are copying complete directory trees you need to individually copy each file and create new folders corresponding to the old folders. |
| GetDirectories() | (DirectoryInfo only) Returns an array of DirectoryInfo objects representing all folders contained in this folder. |
| GetFiles() | (DirectoryInfo only) Returns an array of FileInfo objects representing all files contained in this folder. |
| EnumerateFiles() | Returns an IEnumerable<string> of filenames. You can act on the items in the list before the entire list is returned. |
| GetFileSystemInfos() | (DirectoryInfo only) Returns FileInfo and DirectoryInfo objects representing all objects contained in the folder as an array of FileSystemInfo references. |