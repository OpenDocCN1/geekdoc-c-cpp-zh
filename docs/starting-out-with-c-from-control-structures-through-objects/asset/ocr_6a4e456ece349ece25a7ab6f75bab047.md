image standard. The .txt extension usually indicates that the file contains text. The .doc extension usually indicates that the file contains a Microsoft Word document.

In order for a program to work with a file on the computer's disk, the program must create a file stream object in memory. A file stream object is an object that is associated with a specific file, and provides a way for the program to work with that file. It is called a “stream” object because a file can be thought of as a stream of data.

File stream objects work very much like the cin and cout objects. A stream of data may be sent to cout, which causes values to be displayed on the screen. A stream of data may be read from the keyboard by cin, and stored in variables. Likewise, streams of data may be sent to a file stream object, which writes the data to a file. When data is read from a file, the data flows from the file stream object that is associated with the file, into variables.

# Setting Up a Program for File Input/Output

Just as cin and cout require the iostream file to be included in the program, C++ file access requires another header file. The file fstream contains all the declarations necessary for file operations. It is included with the following statement:

```
#include <fstream>
```

The header file header file defines the data types ofstream, ifstream, and fstream. Before a C++ program can work with a file, it must define an object of one of these data types. The object will be “linked” with an actual file on the computer’s disk, and the operations that may be performed on the file depend on which of these three data types you pick for the file stream object. Table 5-1 lists and describes the file stream data types.

# Table 5-1

| File Stream Data Type | Description |
|---|---|
| ofstream | Output file stream. You create an object of this data type when you want to create a file and write data to it. |
| ifstream | Input file stream. You create an object of this data type when you want to open an existing file and read data from it. |
| fstream | File stream. Objects of this data type can be used to open files for reading, writing, or both. |

> NOTE: In this chapter we discuss only the ofstream and ifstream types. The fstream type is covered in Chapter 12.

# Creating a File Object and Opening a File

Before data can be written to or read from a file, the following things must happen:

+   - A file stream object must be created
+   - The file must be opened and linked to the file stream object.