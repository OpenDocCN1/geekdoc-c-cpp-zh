# 13.1 Introduction

You can read/write data from/to a file using the functions in the ifstream, ofstream, and fstream classes.

Data stored in variables, arrays, and objects are temporary; they are lost when the program terminates. To store the data created in a program permanently, you must save them in a file on a permanent storage medium, such as a disk. The file can be transported and can be read later by other programs. Section 4.11, “Simple File Input and Output,” introduced simple text I/O involving numeric values. This chapter introduces I/O in detail.

C++ provides the ifstream, ofstream, and fstream classes for processing and manipulating files. These classes are defined in the <fstream> header file. The ifstream class is for reading data from a file, the ofstream class is for writing data to a file, and the fstream class can be used for reading and writing data in a file.

C++ uses the term stream to describe a flow of data. If it flows to your program, the stream is called an input stream. If it flows out from your program, it is called an output stream. C++ uses objects to read/write a stream of data. For convenience, an input object is called an input stream and an output object is called an output stream.

You have already used the input stream and output stream in your programs. cin (console input) is a predefined object for reading input from the keyboard, and cout (console output) is a predefined object for outputting characters to the console. These two objects are defined in the <iostream> header file. In this chapter, you will learn how to read/write data from/to files.

# 13.2 Text I/O

Data in a text file can be read by a text editor.

This section demonstrates how to perform simple text input and output.

Every file is placed in a directory in the file system. An absolute file name contains a file name with its complete path and drive letter. For example, c:\examples\scores.txt is the absolute file name for the file scores.txt on the Windows operating system. Here c:\example is referred to as the directory path for the file. Absolute file names are machine dependent. On UNIX, the absolute file name may be /home/liang/example/scores.txt, where /home/liang/example is the directory path for the file scores.txt.

A relative file name is relative to its current working directory. The complete directory path for a relative file name is omitted. For example, scores.txt is a relative file name. If its current working directory is c:\example, the absolute file name would be c:\examples\scores.txt.

# 13.2.1 Writing Data to a File

The ofstream class can be used to write primitive data-type values, arrays, strings, and objects to a text file. Listing 13.1 demonstrates how to write data. The program creates an instance of ofstream and writes two lines to the file scores.txt. Each line consists of first name (a string), middle name initial (a character), last name (a string), and score (an integer).

# LISTING 13.1 TextFileOutput.cpp

```
1 #include <iostream>
2 #include <fstream>
3 using namespace std;
4
5 int main()
6 {
```