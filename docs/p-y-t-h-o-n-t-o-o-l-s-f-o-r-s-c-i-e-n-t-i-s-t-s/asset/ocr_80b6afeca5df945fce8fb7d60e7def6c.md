# # Working with Text Files

A plaintext file consists of human-readable characters encoded using some standard such as ASCII, with no formatting information other than space, tab, and newline characters. Some examples of plaintext files are text files (.txt), Python files (.py), and comma-separated values files (.csv). Plaintext files are cross-platform. You can open and read one using both Window's Notepad and macOS's TextEdit app.

Python's standard library includes built-in functions for reading and writing text files. The pathlib module also includes methods for working with text files. In the sections that follow, we'll first use the built-in functions, and then we'll look at the pathlib alternatives.

# ## Reading a Text File

Using Python, you can read strings from a text file in multiple ways. For example, you can read individual characters, complete lines, the whole file, and so on. To demonstrate, open your system's text editor and enter the following. Be sure to press ENTER after the first two lines:

```
This is the first line.
This is the second line.
This is the third line.
```

Save the file in the file_play folder as lines.txt.

> **NOTE** You can double-click a text file in the Spyder File Explorer to edit and review its contents. You can also generate text files using File ▶ New file on the top toolbar. Use the Save as command to choose the .txt extension.

Now, in the console, enter the following to open, read, and close the file:

```
In [44]: f = open('lines.txt', 'r')

In [45]: f
Out[45]: <_io.TextIOWrapper name='lines.txt' mode='r' encoding='cp1252'>
```

In the first line, we used the built-in open() function to open the file and assign its contents to the f variable (short for "file"). The open() function took two arguments. The first was the name of the text file. Because this file is in the current working directory, you didn't need to include a path. For files not in the current working directory, you would need to pass either an absolute or relative path.

The second argument was an access mode, which sets the type of operations possible in the opened file, such as read, write, append, and so on. The 'r' informs Python that you want to open the file as read-only. This protects the file from modification. Although read-only is the default mode, explicitly including the 'r' argument makes your intention clear. Table 12-4 includes some common file access modes in Python.