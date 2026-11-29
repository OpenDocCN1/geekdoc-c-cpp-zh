If a requested input file is missing, the open operation will fail. You can test the current state of a stream by using the fail method. As a programmer, you have a responsibility to check for this error and report it to the user.

```
```
if (infile.fail()) Error("Could not open file.")
```
```

You may want to recover from such an input file failure (for example, if the user accidentally typed a non-existent filename), and try to open the input stream once again. In such cases, you must first clear the “fail state” that the input stream variable will be in after such a failure. You can do this by calling the clear method on the stream, as exemplified below.

```
```
infile.clear();
```
```

+   3. Transfer the data. Once you have opened the data files, you then use the appropriate stream operations to perform the actual I/O operations. For an input file, these operations read data from the file into your program; for an output file, the operations transfer data from the program to the file. To perform the actual transfers, you can choose any of several strategies, depending on the application. At the simplest level, you can read or write files character by character. In some cases, however, it is more convenient to process files line by line. At a still higher level, you can choose to read and write formatted data. Doing so allows you to intermix numeric data with strings and other data types.

+   4. Close the file. When you have finished all data transfers, you need to indicate that fact to the file system by calling the stream method close. This operation, called closing the file, breaks the association between a stream variable and the actual file.

```
```
infile.close();
```
```

# Standard Streams

The standard I/O library defines three special

Stream is a sequence of data elements made available over time.

THEORY