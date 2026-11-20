```
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);
```

# 10.5 Opening, reading, and writing binary files

Reading and writing data from a binary file are accomplished using the () and write() functions. When compared to dealing with text files, binary files are a little harder to work with since the syntax requires the usage of extra parameters. The functions read () and write () need four parameters to operate properly.

The following is the fundamental syntax for accessing a binary file in C:

The function () reads the data from the specified address, size, number of data items, and file pointer.

The following is the fundamental syntax for writing to a binary file in C:

File writing is done using the function write (data address, size of data, number of data items, file pointer). It is necessary to utilize the write () method to write into a binary file. The functions require the following two arguments:

+   - Address of the data that will be written to the disc
+   - Amount of data that will be written to disc

# 10.6 Deleting and renaming files

The remove () method is responsible for removing a file from storage. For example, the function remove ("myfile.dat") removes the file myfile.dat from memory. The remove () function accepts a C-style string of any length as an argument. A string-type variable cannot be used as an argument; instead, you must use the.c str () function to convert them to a regular C++ string variable type.

```
#includestdio.h> //for the delete() and rename() functions ( )
```