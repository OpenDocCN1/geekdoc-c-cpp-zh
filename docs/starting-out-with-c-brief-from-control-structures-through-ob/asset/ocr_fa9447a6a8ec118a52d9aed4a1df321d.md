A stream of data may be read from the keyboard by cin, and stored in variables. Likewise, streams of data may be sent to a file stream object, which writes the data to a file. Data that is read from a file flows from a file stream object into other variables.

The fstream header file defines the data types ofstream, ifstream, and fstream. Before a C++ program can work with a file, it must define an object of one of these data types. The object will be “linked” with an actual file on the computer’s disk, and the operations that may be performed on the file depend on which of these three data types you pick for the file stream object. Table 3-15 lists and describes the file stream data types.

| File Stream Data Type | Description |
| :--- | :--- |
| ofstream | Output file stream. This data type can be used to create files and write data to them. With the ofstream data type, data may only be copied from variables to the file, but not vice versa. |
| ifstream | Input file stream. This data type can be used to open existing files and read data from them into memory. With the ifstream data type, data may only be copied from the file into variables, not vice versa. |
| fstream | File stream. This data type can be used to create files, write data to them, and read data from them. With the fstream data type, data may be copied from variables into a file, or from a file into variables. |

> NOTE: In this section we only discuss the ofstream and ifstream types. The fstream type is covered in Chapter 12.

Here are example statements that define ofstream and ifstream objects:

```
ofstream outputFile;
ifstream inputFile;
```

The statements above define the objects outputFile and inputFile. outputFile is of the ofstream type, so data can be written to any file associated with it. inputFile is of the ifstream type, so data can be read from any file it is associated with.

# Opening a File

Before data can be written to or read from a file, the file must be opened. Outside of the C++ program, a file is identified by its name. Inside a C++ program, however, a file stream object identifies a file. The object and the file name are linked when the file is opened.

Files are opened through the open member function of a file stream object. Assume inputFile is an ifstream object, defined as:

```
ifstream inputFile;
```

For example, the following statement uses inputFile to open a file named customer.dat:

```
inputFile.open("customer.dat");
```