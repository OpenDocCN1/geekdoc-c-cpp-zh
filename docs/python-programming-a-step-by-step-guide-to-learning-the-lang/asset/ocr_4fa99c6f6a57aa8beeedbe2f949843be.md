For example:

```
numbers = [1, 2, 3, 4, 5]
numbers.remove(3)
print(numbers) # Output: [1, 2, 4, 5]
```

In this example, the remove() method is used to remove the value 3 from the list numbers. After the method is called, the list contains the values 1, 2, 4, and 5, and the value 3 is no longer present in the list.

# 9.6 Directories in Python

In Python, a directory is a file system folder that contains other files or directories. Python provides several built-in modules, such as os and os.path, that make it easy to interact with the file system and manipulate directories.

The os module provides a way to interact with the underlying operating system, including creating, moving, and deleting files and directories. The os.path module provides additional functionality for working with file and directory paths, such as checking whether a path is a file or a directory, and joining multiple paths together.

With the os and os.path modules, you can perform various operations on directories in Python such as:

+   - Creating new directories
+   - Changing the current working directory
+   - Listing the contents of a directory
+   - Removing a directory
+   - Renaming a directory
+   - Checking if a directory exists

These modules are a powerful tool for automating common file and directory tasks, and for creating scripts that manipulate the file system in various ways.

# 9.6.1 mkdir() Method

The os.mkdir() method in Python is a function that creates a new directory with the specified name. It takes one argument, which is the name of the directory to be created.

Syntax : os.mkdir(path, mode = 0o777, *, dir_fd = None)