# Introduction to File I/O

File Input/Output (I/O) operations in C are essential for handling data persistence. They allow you to read information from files (Input) and write data to files (Output). Understanding file I/O is crucial for building applications that need to store or retrieve data over multiple runs.

In C, file operations are facilitated through file streams. A file stream is an abstraction that represents a connection to an external file. The standard library provides functions like fopen(), fclose(), fread(), and fwrite() to perform file I/O.

Let’s start by discussing the basics of file opening and closing in C. The fopen() function is used to open a file and returns a file pointer, which is a handle to the file. The syntax is as follows:

```
FILE *fptr;
fptr = fopen("filename.txt", "mode");
```