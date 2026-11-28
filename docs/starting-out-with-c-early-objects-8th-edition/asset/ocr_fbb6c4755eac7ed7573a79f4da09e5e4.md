The first statement defines an `ofstream` object named `outputFile`. The second statement then calls the object's `open` member function, passing it the string "`Employees.txt`" as an argument. This opens a file named `Employees.txt` and links it with `outputFile`. If the specified file did not previously exist, it will be created. If the specified file already exists, it will be erased and a new file with the same name will be created. After this code executes, you will be able to use `outputFile` to write data to the `Employees.txt` file.

Sometimes, when opening a file, you will need to specify its full path as well as its name. For example, on a Windows system the following statement opens the file `C:\data\inventory.txt` and links it with `inputFile`:

```
inputFile.open("C:\\data\\inventory.txt");
```

> **NOTE:** Notice the use of two backslashes in the file's path. As mentioned before in this text, two backslashes are needed to represent one backslash in a string literal.

It is possible to define a file stream object and open a file all in one statement. Here is an example that defines an `ifstream` object named `inputFile`, opens the `Customers.txt` file, and associates `inputFile` with it:

```
ifstream inputFile("Customers.txt");
```

And here is an example that defines an `ofstream` object named `outputFile`, opens the `Employees.txt` file, and associates `outputFile` with it:

```
ofstream outputFile("Employees.txt");
```

# Closing a File

The opposite of opening a file is closing it. Although a program's files are automatically closed when the program shuts down, it is a good programming practice to write statements that explicitly close them. Here are two reasons a program should close files when it is finished using them:

+   Most operating systems temporarily store data in a *file buffer* before it is written to a file. A file buffer is a small “holding section” of memory that file-bound data is first written to. The data is not actually written to the file until the buffer is full. This is done to improve the system’s performance because doing file I/O is much slower than processing data in memory. Closing a file causes any unsaved data still in a buffer to be written out to its file. This ensures that all the data the program intended to write to the file is actually in it if you need to read it back in later in the same program.

+   Some operating systems limit the number of files that may be open at one time. When a program closes files that are no longer being used, it will not deplete more of the operating system’s resources than necessary.

Calling the file stream object's `close` member function closes the file associated with it. Here is an example:

```
inputFile.close();
```