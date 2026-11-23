(continued)

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| LastAccessTime | Time the file or folder was last accessed |
| LastWriteTime | Time the file or folder was last modified |
| Name | Name of the file or folder |
| Root (DirectoryInfo only) | The root portion of the path |
| Length (FileInfo only) | The size of the file in bytes |

You can also perform actions on the file system object using the methods in the following table.

| METHOD | PURPOSE |
| :--- | :--- |
| Create() | Creates a folder or empty file of the given name. For a FileInfo this also returns a stream object to let you write to the file. (Streams are covered later in this chapter.) |
| Delete() | Deletes the file or folder. For folders, there is an option for the Delete to be recursive. |
| MoveTo() | Moves and/or renames the file or folder. |
| CopyTo() | (FileInfo only) Copies the file. Note that there is no copy method for folders. If you are copying complete directory trees you will need to individually copy each file and create new folders corresponding to the old folders. |
| GetDirectories() | (DirectoryInfo only) Returns an array of DirectoryInfo objects representing all folders contained in this folder. |
| GetFiles() | (DirectoryInfo only) Returns an array of FileInfo objects representing all files contained in this folder. |
| GetFileSystemInfos() | (DirectoryInfo only) Returns FileInfo and DirectoryInfo objects representing all objects contained in this folder, as an array of FileSystemInfo references. |

Note that these tables list the main properties and methods and are not intended to be exhaustive.

> The preceding tables do not list most of the properties or methods that allow you to write to or read the data in files. This is actually done using stream objects, which are covered later in this chapter. FileInfo also implements a number of methods — Open(), OpenRead(), OpenText(), OpenWrite(), Create(), and CreateText() — that return stream objects for this purpose.

Interestingly, the creation time, last access time, and last write time are all writable:

```
// displays the creation time of a file
// then changes it and displays it again
FileInfo test = new FileInfo(@"C:\My test.txt");
Console.WriteLine(test.Exists.ToString());
Console.WriteLine(test.CreationTime.ToString());
test.CreationTime = new DateTime(2010, 1, 1, 7, 30, 0);
Console.WriteLine(test.CreationTime.ToString());
```

Running this application produces results similar to the following:

True
2/5/2009 2:59:32 PM
1/1/2010 7:30:00 AM