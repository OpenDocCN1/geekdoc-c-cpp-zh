# The syntax for creating a FileStream object

```
gcnew FileStream(path, mode[, access[, share]])
```

# Members in the FileMode enumeration

| Member | Description |
|---|---|
| Append | Opens the file if it exists and seeks to the end of the file. If the file doesn't exist, it's created. This member can only be used with Write file access. |
| Create | Creates a new file. If the file already exists, it's overwritten. |
| CreateNew | Creates a new file. If the file already exists, an exception is thrown. |
| Open | Opens an existing file. If the file doesn't exist, an exception is thrown. |
| OpenOrCreate | Opens a file if it exists, or creates a new file if it doesn't exist. |
| Truncate | Opens an existing file and truncates it so its size is zero bytes. |

# Members in the FileAccess enumeration

| Member | Description |
|---|---|
| Read | Data can be read from the file, but not written to it. |
| ReadWrite | Data can be read from and written to the file. This is the default. |
| Write | Data can be written to the file but not read from it. |

# Members in the FileShare enumeration

| Member | Description |
|---|---|
| None | The file cannot be opened by other applications. |
| Read | Allows other applications to open the file for reading only. This is the default. |
| ReadWrite | Allows other applications to open the file for both reading and writing. |
| Write | Allows other applications to open the file for writing only. |

# Common method of the FileStream class

| Method | Description |
|---|---|
| Close() | Closes the file stream and releases any resources associated with it. |

# Code that creates a FileStream object for writing

```
String^ path = "C:\\C++ 2008\\Files\\Products.txt";
FileStream^ fs = gcnew FileStream(path, FileMode::Create, FileAccess::Write);
```

# Code that creates a new FileStream object for reading

```
String^ path = "C:\\C++ 2008\\Files\\Products.txt";
FileStream^ fs = gcnew FileStream(path, FileMode::Open, FileAccess::Read);
```

# Note

+   - Operating system level permissions may limit which file access and file share options you can use.