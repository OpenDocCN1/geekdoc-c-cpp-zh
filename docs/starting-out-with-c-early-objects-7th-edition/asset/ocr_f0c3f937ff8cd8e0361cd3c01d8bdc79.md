+   3. Open the file.
+   4. Use the file.
+   5. Close the file.

# Step 1: Include the header file needed to perform file input/output.

Just as `cin` and `cout` require the `iostream` file to be included in the program, C++ file access requires another header file. The file `fstream` contains all the definitions necessary for file operations. It is included with the following statement:

```
#include <fstream>
```

# Step 2: Define a file stream object.

The next step in setting up a program to perform file I/O is to define one or more file stream objects. They are called stream objects because a file can be thought of as a stream of data. File stream objects work very much like `cin` and `cout` objects. A stream of data can be sent to `cout`, which causes values to be displayed on the screen. A stream of data can be sent to `cin`, which causes values to be stored in variables. Likewise, streams of data can be sent to a file stream object, which writes the data to a file. Data that is read from a file flows from a file stream object into other variables.

The `fstream` header file contains definitions for the data types `ofstream`, `ifstream`, and `fstream`. Before a C++ program can work with a file, it must define an object of one of these data types. The data type chosen depends on whether the program will perform only secondary storage operations on the file and the operations that may be performed on that file depend on which of these three file data types you pick for the file stream object. Table 3-14 lists and describes file stream data types.