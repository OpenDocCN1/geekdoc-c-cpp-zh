
## Manipulating Files and the Registry

### WHAT'S IN THIS CHAPTER?

- Exploring the directory structure
- Moving, copying, and deleting files and folders
- Reading and writing text in files
- Reading and writing keys in the registry
- Reading and writing to isolated storage

This chapter examines how to perform tasks involving reading from and writing to files and the C# system registry. Microsoft has provided very intuitive object models covering these areas, and in this chapter, you learn how to use .NET base classes to perform the listed tasks. In the case of file system operations, the relevant classes are almost all found in the System.IO namespace, whereas registry operations are dealt with by classes in the Microsoft.Win32 namespace.

> The .NET base classes also include a number of classes and interfaces in the System.Runtime.Serialization namespace concerned with serialization — that is, the process of converting data (for example, the contents of a document) into a stream of bytes for storage. This chapter does not focus on these classes; it focuses on the classes that give you direct access to files.

Note that security is particularly important when modifying either files or registry entries. Security is covered entirely in Chapter 21, "Security." In this chapter, however, we assume that you have sufficient access rights to run all the examples that modify files or registry entries, which should be the case if you are running from an account with administrator privileges.

### MANAGING THE FILE SYSTEM

The classes that are used to browse around the file system and perform operations such as moving, copying, and deleting files are shown in Figure 29-1.

![](img/70ec1e507fa16a933b9a183760a019c9_833_0.png)

### FIGURE 29-1

The following list explains the function of these classes:

- System.MarshalByRefObject — This is the base object class for .NET classes that are remotable; it permits marshaling of data between application domains. The rest of the items in this list are part of the System.IO namespace.
- FileSystemInfo — This is the base class that represents any file system object.
- FileInfo and File — These classes represent a file on the file system.
- DirectoryInfo and Directory — These classes represent a folder on the file system.
- Path — This class contains static members that you can use to manipulate pathnames.
- DriveInfo — This class provides properties and methods that provide information on a selected drive.

> In Windows, the objects that contain files and that are used to organize the file system are termed folders. For example, in the path C:\My Documents\ReadMe.txt, ReadMe.txt is a file and My Documents is a folder. Folder is a very Windows-specific term; on virtually every other operating system the term directory is used in place of folder, and in accordance with Microsoft's goal to design .NET as a platform-independent technology, the corresponding .NET base classes are called directory and DirectoryInfo. However, due to the potential for confusion with LDAP directories (as discussed in the online Chapter 52, "Directory Services"), and because this is a Windows book, we'll stick to the term folder in this discussion.

### .NET Classes That Represent Files and Folders

You will notice from the previous list that two classes are used to represent a folder and two classes are used to represent a file. Which one of these classes you use depends largely on how many times you need to access that folder or file:

- Directory and File contain only static methods and are never instantiated. You use these classes by supplying the path to the appropriate file system object whenever you call a member method. If you want to do only one operation on a folder or file, using these classes is more efficient because it saves the overhead of instantiating a .NET class.

DirectoryInfo and FileInfo implement roughly the same public methods as Directory and File, as well as some public properties and constructors, but they are stateful and the members of these classes are not static. You need to instantiate these classes before each instance is associated with a particular folder or file. This means that these classes are more efficient if you are performing multiple operations using the same object. That's because they read in the authentication and other information for the appropriate file system object on construction, and then do not need to read that information again, no matter how many methods you call against each object (class instance). In comparison, the corresponding stateless classes need to check the details of the file or folder again with every method you call.

In this section, you mostly use the FileInfo and DirectoryInfo classes, but it so happens that many (though not all) of the methods called are also implemented by File and Directory (although in those cases these methods require an extra parameter — the pathname of the file system object; also, a couple of the methods have slightly different names). For example:

```
FileInfo myFile = new FileInfo(@"C:\Program Files\My Program\ReadMe.txt");
```

```
myFile.CopyTo(@"D:\Copies\ReadMe.txt");
```

has the same effect as:

```
File.Copy(@"C:\Program Files\My Program\ReadMe.txt", @"D:\Copies\ReadMe.txt");
```

The first code snippet takes slightly longer to execute because of the need to instantiate a FileInfo object, myFile, but it leaves myFile ready for you to perform further actions on the same file. By using the second example, there is no need to instantiate an object to copy the file.

You can instantiate a FileInfo or DirectoryInfo class by passing to the constructor a string containing the path to the corresponding file system object. You have just seen the process for a file. For a folder, the code looks similar:

```
DirectoryInfo myFolder = new DirectoryInfo(@"C:\Program Files");
```

If the path represents an object that does not exist, an exception will not be thrown at construction, but will instead be thrown the first time that you call a method that actually requires the corresponding file system object to be there. You can find out whether the object exists and is of the appropriate type by checking the Exists property, which is implemented by both of these classes:

```
FileInfo test = new FileInfo(@"C:\Windows");
```

```
Console.WriteLine(test.Exists.ToString());
```

Note that for this property to return true, the corresponding file system object must be of the appropriate type. In other words, if you instantiate a FileInfo object supplying the path of a folder, or you instantiate a DirectoryInfo object supplying the path of a file, Exists will have the value false. Most of the properties of DirectoryInfo objects will raise an exception if possible — they won't necessarily throw an exception just because the wrong type of object has been called, unless they are asked to do something that really is impossible. For example, the preceding code snippet might first display false (because C:\Windows is a folder). However, it still displays the time the folder was created because a folder still has that information. But if you tried to open the folder as if it were a file, using the FileInfo.Open() method, you'd get an exception.

After you have established whether the corresponding file system object exists, you can (if you are using the FileInfo or DirectoryInfo class) find out information about it using the properties in the following table.

| PROPERTY | DESCRIPTION |
| :--- | :--- |
| CreationTime | Time in which the file or folder was created |
| DirectoryName (FileInfo only) | Full pathname of the containing folder |
| Parent (DirectoryInfo only) | The parent directory of a specified subdirectory |
| Exists | Whether a file or folder exists |
| Extension | Extension of the file; it returns blank for folders |
| FullName | Full pathname of the file or folder |
