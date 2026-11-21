# System::IO classes used to work with drives and directories

| Class | Description |
|---|---|
| Directory | Used to create, edit, delete, or get information on directories (folders). |
| File | Used to create, edit, delete, or get information on files. |
| Path | Used to get path information from a variety of platforms. |

# Common methods of the Directory class

| Method | Description |
|---|---|
| Exists(path) | Returns a Boolean value indicating whether a directory exists. |
| CreateDirectory(path) | Creates the directories in a specified path. |
| Delete(path) | Deletes the directory at the specified path. The directory must be empty. |
| Delete(path, recursive) | Deletes the directory at the specified path. If true is specified for the recursive argument, any subdirectories and files in the directory are deleted. If false is specified, the directory must be empty. |

# Common methods of the File class

| Method | Description |
|---|---|
| Exists(path) | Returns a Boolean value indicating whether a file exists. |
| Delete(path) | Deletes a file. |
| Copy(source, dest) | Copies a file from a source path to a destination path. |
| Move(source, dest) | Moves a file from a source path to a destination path. |

# A statement that simplifies references to the System::IO classes

```
using namespace System::IO;
```

# Code that uses some of the Directory methods

```
String^ dir = "C:\\C++ 2008\\Files\\";
if (!Directory::Exists(dir))
    Directory::CreateDirectory(dir);
```

# Code that uses some of the File methods

```
String^ path = dir + "Products.txt";
if (File::Exists(path))
    File::Delete(path);
```

# Description

+   - The classes for managing directories, files, and paths are stored in the System::IO namespace.
+   - To use the classes in the System::IO namespace, you should include a using statement. Otherwise, you have to qualify the references to its classes with System::IO.
+   - All of the methods of the Directory, File, and Path classes are static methods.

Figure 17-1 The classes for managing directories, files, and paths