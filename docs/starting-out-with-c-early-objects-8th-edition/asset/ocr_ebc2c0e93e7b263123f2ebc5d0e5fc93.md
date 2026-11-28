# Table 13-1 File Mode Flags

| File Mode Flag | Meaning |
|---|---|
| `ios::app` | Append: output will always take place at the end of the file. |
| `ios::ate` | At end: output will initially take place at the end of the file. |
| `ios::binary` | Binary: data read or written to the file is in binary form. |
| `ios::in` | Input: the file will allow input operations. If the file does not exist, the open will fail. |
| `ios::out` | Output: the file will allow output operations. If the file does not exist, an empty file of the given name is created. |
| `ios::trunc` | Truncate: if the file being opened exists, its contents are discarded and its size is truncated to zero. |

The _binary_ or operator | can be used to combine the effect of two or more flags. For example, the open mode

```
ios::in | ios::out | ios::ate
```

causes the file to be opened for both input and output, with output initially taking place at the end of the file. Here is an example of opening three files for input, output, and input-output using fstream:

```
fstream inFile, outFile, inOutFile;
inFile.open("in.txt", ios::in);
outFile.open("out.txt", ios::out);
outFile.open("inout.txt", ios::in | ios::out);
```

**NOTE:** When used by itself, the `ios::out` flag causes the contents of an existing file to be deleted, the assumption being that the programmer wants to overwrite the file. If `ios::out` is combined with `ios::app`, the contents of the existing file are preserved, and all new data is appended to the end of the file.

# Using Constructors to Open Files

Each of the three stream classes `ifstream`, `ofstream`, and `fstream` has a constructor that takes the name of a file and a file mode and opens the file when the object is created. This allows you to create the stream object and open the file in a single statement:

```
fstream outFile("inout.txt", ios::in | ios::out);
```

# Output Formatting and I/O Manipulators

The I/O manipulators you learned about in Chapter 3 can be used on stream objects. In particular, the manipulators