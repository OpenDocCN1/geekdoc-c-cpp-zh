Turning an object into a “flattened” type, like a string, is often called marshalling. Marshalling is useful for saving objects to disk or sending them across a network.

The main advantage of a string stream over a standard C++ string is that, in addition to data, the object knows where the next read or write operation will take place, also called current position. There may also be performance benefits depending on the particular implementation of string streams. For example, if you need to append a lot of strings together, it might be more efficient to use a string stream, instead of repeatedly calling the += operator on a string object.

# FILE STREAMS

Files lend themselves very well to the stream abstraction because reading and writing files always involves a position in addition to the data. In C++, the ofstream and ifstream classes provide output and input functionality for files. They are defined in the <fstream> header file.

When dealing with the file system, it is especially important to detect and handle error cases. The file you are working with could be on a network file store that just went offline, or you may be trying to write to a file that is located on a disk that is full. Maybe you are trying to open a file to which the current user does not have permissions to. Error conditions can be detected by using the standard error handling mechanisms described earlier.

The only major difference between output file streams and other output streams is that the file stream constructor can take the name of the file and the mode in which you would like to open it. The default mode is write, ios_base::out, which starts writing to a file at the beginning, overwriting any existing data. You can also open an output file stream in append mode by specifying the constant ios_base::app as second argument to the file stream constructor. The following table lists the different constants that are available:

| CONSTANT | DESCRIPTION |
| :--- | :--- |
| ios_base::app | Open and go to the end before each write operation. |
| ios_base::ate | Open and go to the end immediately after opening. |
| ios_base::binary | Perform input and output in binary mode (as opposed to text mode). |
| ios_base::in | Open for input. |
| ios_base::out | Open for output. |
| ios_base::trunc | Open and truncate any existing data. |

The following program opens the file test and outputs the arguments to the program. The ifstream and ofstream destructors will automatically close the underlying file, so there is no need to explicitly call close():