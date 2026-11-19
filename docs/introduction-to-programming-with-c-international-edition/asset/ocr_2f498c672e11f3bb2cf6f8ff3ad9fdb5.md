`input.eof()` is still `false`. Afterward, the program attempts to read another character; `input.eof()` now becomes `true`. However, the extraneous garbage character has already been sent to the output file.

The correct code in Listing 13.7 reads a character (line 29) and checks `eof()` (line 30). If `eof()` is `true`, the character is not put to `output`; otherwise, it is copied (line 32). This process continues until `eof()` returns `true`.

+   1. 13.7 What are the differences between `getline` and `get` functions?
+   2. 13.8 What function do you use to write a character?

# 13.5 fstream and File Open Modes

You can use `fstream` to create a file object for both input and output.

In the preceding sections, you used the `ofstream` to write data and the `ifstream` to read data. Alternatively, you can use the `fstream` class to create an input or output stream. It is convenient to use `fstream` if your program needs to use the same stream object for both input and output. To open an `fstream` file, you have to specify a file _open mode_ to tell C++ how the file will be used. The file modes are listed in Table 13.1.

| Mode | Description |
| :--- | :--- |
| ios::in | Opens a file for input. |
| ios::out | Opens a file for output. |
| ios::app | Appends all output to the end of the file. |
| ios::ate | Opens a file for output. If the file already exists, move to the end of the file. Data can be written anywhere in the file. |
| ios::trunc | Discards the file's contents if the file already exists. (This is the default action for ios::out.) |
| ios::binary | Opens a file for binary input and output. |

**Note**

Some of the file modes also can be used with `ifstream` and `ofstream` objects to open a file. For example, you may use the `ios::app` mode to open a file with an `ofstream` object so that you can append data to the file. However, for consistency and simplicity, it is better to use the file modes with the `fstream` objects.

**Note**

Several modes can be combined using the `|` operator. This is a bitwise inclusive-OR operator. See Appendix E for more details. For example, to open an output file named city.txt for appending data, you can use the following statement:

```
stream.open("city.txt", ios::out | ios::app);
```

Listing 13.8 gives a program that creates a new file named city.txt (line 11) and writes data to the file. The program then closes the file and reopens it to append new data (line 19), rather than overriding it. Finally, the program reads all data from the file.