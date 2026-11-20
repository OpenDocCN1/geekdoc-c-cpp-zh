
## Knowing the class constructors and methods

Table 1-1 lists the main constructors and methods of the File class.

| Constructor | Description |
| :--- | :--- |
| `File(String pathname)` | Creates a file with the specified pathname. |

| Field | Description |
| :--- | :--- |
| `String separator` | Separates components of a pathname on this system; usually is \\ or /. |

| Method | Description |
| :--- | :--- |
| `boolean canRead()` | Determines whether the file can be read. |
| `boolean canWrite()` | Determines whether the file can be written. |
| `boolean createNewFile()` | Creates the file on the hard drive if it doesn't exist. The method returns true if the file was created or false if the file already existed. |
| `boolean delete()` | Deletes the file or directory. The method returns true if the file was deleted successfully. |
| `boolean exists()` | Returns true if the file exists on the hard drive and false if the file doesn't exist. |
| `String getCanonicalPath()` | Returns the complete path to the file, including the drive letter if run on a Windows system; throws IOException. |
| `String getName()` | Gets the name of this file. |
| `String getParent()` | Gets the name of the parent directory of this file or directory. |
| `File getParentFile()` | Gets a File object representing the parent directory of this file or directory. |
| `boolean isDirectory()` | Returns true if this File object is a directory or false if it is a file. |
| `boolean isFile()` | Returns true if this File object is a file or false if it is a directory. |
| `boolean isHidden()` | Returns true if this file or directory is marked by the operating system as hidden. |
| `long lastModified()` | Returns the time when the file was last modified, expressed in milliseconds since 00:00:00 a.m., January 1, 1970. |
| `long length()` | Returns the size of the file in bytes. |
| `String[] list()` | Returns an array of String objects with the name of each file and directory in this directory. Each string is a simple filename, not a complete path. If this File object is not a directory, the method returns null. |
| `File[] listFiles()` | Returns an array of File objects representing each file and directory in this directory. If this File object is not a directory, the method returns null. |
| `static File[] listRoots()` | Returns an array containing a File object for the root directory of every file system available on the Java runtime. Unix systems usually have just one root, but Windows systems have a root for each drive. |
| `boolean mkdir()` | Creates a directory on the hard drive from this File object. The method returns true if the directory was created successfully. |
| `boolean mkdirs()` | Creates a directory on the hard drive from this File object, including any parent directories that are listed in the directory path but don't already exist. The method returns true if the directory was created successfully. |
| `boolean renameTo(File dest)` | Renames the File object to the specified destination File object. The method returns true if rename was successful. |
| `boolean setLastModified(long time)` | Sets the last modified time for the File object. The method returns true if the time was set successfully. |
| `boolean setReadOnly()` | Marks the file as read-only. The method returns true if the file was marked successfully. |
| `String toString()` | Returns the pathname for this file or directory as a string. |

### Creating a File object

To create a File object, you call the File constructor, passing a string representing the filename as a parameter. Here's an example:

```
File f = new File("hits.log");
```

Here the file's name is hits.log, and it lives in the current directory, which usually is the directory from which the Java Virtual Machine (JVM) was started.

If you don't want the file to live in the current directory, you can supply a complete pathname in the parameter string. You're now entering one of the few areas of Java that becomes system-dependent, however, because the way you write pathnames depends on the operating system you're using. The pathname c:\logs\hits.log is valid for Windows systems, for example, but not on Unix or Macintosh systems, which don't use drive letters and use forward slashes instead of backslashes to separate directories.

If you hard-code pathnames as string literals, the backslash character is the escape character for Java strings. Thus you must code two backslashes to get one backslash in the pathname. You must code the path c:\logs\hits.log like this:

![](img/a7a3ea72276c112c1453bb006c12f3e8_745_0.png)

```
String path = "c:\\logs\\hits.log";
```

### Creating a file

Creating a File object doesn't create a file on the hard drive. Instead, it creates an in-memory object that represents a file or directory that may or may not actually exist on the hard drive. To find out whether the file or directory exists, you can use the exists method, as in this example:

```
File f = new File(path);
if (!f.exists())
    System.out.println("The input file does not exist!");
```

Here an error message is displayed on the console if the file doesn't exist.

To create a new file on the hard drive, create a File object with the filename you want to use and then use the createNewFile method, like this:

```
File f = new File(path);
if (f.createNewFile())
    System.out.println("File created.");
else
    System.out.println("File could not be created.");
```

Note that the `createNewFile` method returns a boolean that indicates whether the file was created successfully. If the file already exists, `createNewFile` returns false, so you don't have to use the `exists` method before you call `createNewFile`.

When you create a file with the `createNewFile` method, the file doesn't have anything in it. If you want the file to contain data, you can use the classes I describe in Book VIII, Chapter 2, to write information to the file.

![](img/a7a3ea72276c112c1453bb006c12f3e8_746_0.png)

### Getting information about a file

Several of the methods of the `File` class simply return information about a file or directory. You can find out whether the `File` object represents a file or directory, for example, by calling its `isDirectory` or `isFile` method. Other methods let you find out whether a file is read-only or hidden, or retrieve the file's age and the time when it was last modified.

You can get the name of the file represented by a `File` object in several popular ways:

- To get just the filename, use the `getName` method. This method returns a string that includes just the filename, not the complete path.
- To get the path that was specified to create the `File` object (such as `\log\hit.log`), use the `toString` method instead.
- To get the full path for a file — that is, the complete path including the drive letter (for Windows systems) and all the directories and subdirectories leading to the file — use the `getCanonicalPath` method. This method removes any system-dependent idiosyncrasies such as relative paths, dots (which represent the current directory), and double dots (which represent the parent directory) to get the file's actual path.

### Getting the contents of a directory

A `directory` is a file that contains a list of other files or directories. Because a directory is just a special type of file, it's represented by an object of the `File` class. You can tell whether a particular `File` object is a directory by calling its `isDirectory` method. If this method returns true, the `File` is a directory. Then you can get an array of all the files contained in the directory by calling the `listFiles` method.

The following code snippet lists the name of every file in a directory whose pathname is stored in the `String` variable `path`:

```
File dir = new File(path);
if (dir.isDirectory())
{
    File[] files = dir.listFiles();
    for (File f : files)
        System.out.println(f.getName());
}
```
