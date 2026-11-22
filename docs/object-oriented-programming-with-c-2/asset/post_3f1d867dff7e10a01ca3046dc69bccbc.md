
- The get() is a member function of istream class. It is to accept a character from the input device. The put() is a member function of the ostream class. It is to display a character on the output device.

- The member function getline() enables us to accept a string up to a new line character. Even the white spaces can be part of the input string. The write() is another member function of ostream class and it displays the specified number of characters in a string.

- The ios class includes a number of member functions and flags, which are used to display the outputs in desirable fashion. The member functions should be invoked with an object of the ostream class.

- Manipulators offer much easier formatting facility. They provide all the features supported by the ios class functions but with increased degree of convenience.

- Unlike the ios class functions, the manipulators can be directly inserted into the stream. For this reason, the manipulators are preferred over the ios class functions especially while displaying columnar data.

## REVIEW QUESTIONS

- 17.1 What is a stream?
- 17.2 Distinguish between input stream and output stream.
- 17.3 Give an account of built-in classes, which support I/O operations in C++.
- 17.4 Explain the syntax and working of put() and get() member functions.
- 17.5 Explain the syntax and working of getline() member function.
- 17.6 Explain the syntax and working of write() member function.
- 17.7 Give an account of formatting facility provided through ios functions.
- 17.8 Explain width(), precision(), fill() member functions.
- 17.9 Explain setw(), setprecision() and setfill() manipulators.
- 17.10 Explain the significance of various flags supported by ios class.

## True or False Questions

- 17.1 The inclusion of iostream.h in a program is optional.
- 17.2 The class ios is the base class for the classes istream and ostream.
- 17.3 The ios flags can be set or unset using the member functions only.
- 17.4 cin is the object of istream class and cout is the object of ostream class.
- 17.5 Manipulators and ios member functions can be used interchangeably.
- 17.6 The get() function can be used to accept a line of text.
- 17.7 We can not create manipulators of our own.
- 17.8 Manipulators with arguments should be created with the help of classes and friend functions.
- 17.9 The header file iomanip.h should be included as part of each program.
- 17.10 The following segment of code:
```
int i = 12345;
cout << setw(2) << i;
```
produces an error since the number of digits in the number i is more than the specified width.
- 17.11 The number of digits displayed after the decimal point for a float number is eight by default.
- 17.12 The member function fill() and the manipulator setfill() do the same operation.

## PROGRAMMING EXERCISES

- 17.1 Write a program to accept words that form a sentence and display them in a sentence with a full stop at the end.

- 17.2 Write a program to accept five words possibly with spaces and display them.

- 17.3 Write a program to accept the details of five students like regno, name, percentage of marks and display them in tabular format.

- 17.4 Create a user-defined manipulator of your own.

- 17.5 Create a manipulator of your own with arguments.

## Chapter 18 File Handling

### 18.1 Introduction

Each program revolves around some data. It requires some inputs; performs manipulations over them; produces required outputs. So far, in all our earlier programs, the inputs originated from the standard input device, keyboard, with the help of cin, getchar( ) and gets( ). We displayed the outputs produced, through the standard output device, screen, by the use of library facilities cout, putchar( ) and puts( ). This scheme of I/O operations suffers from the following drawbacks:

Firstly, the data involved in the I/O operations are lost when the program is exited or when the power goes off.

Secondly, this scheme is definitely not ideal for programs, which involve voluminous data. But, many real life programming circumstances require to deal with large amount of data and require the data to be permanently available even when the program is exited or when the power goes off. This is where the concept of files comes into picture.

A file is defined to be a collection of related data stored on secondary storage device like disk. It is a named storage on secondary storage devices. The concept of files enables us to store large amount of data permanently on the secondary storage devices. The ability to store large amount of data and the ability to store them permanently are attributed to the physical characteristics of the devices.

The beauty of the C++ language is that even file handling is also brought under the umbrella of OOPs concept. The files and the operations over them are bundled into objects. We will now learn the built-in classes, which support file handling and put them to use.

### 18.2 Built-in Classes for File I/O Operations

The class fstreambase is derived from the basic class ios. The class ifstream is derived from both istream and fstreambase and similarly, the class ofstream is derived from both the ostream and fstreambase. Both ifstream and ofstream act as base classes for fstream class. The class filebuf is derived from the class streambuf. The complete class hierarchy is shown in Fig. 18.1. Central to file handling are three classes. They are ifstream, ofstream and fstream. Since all these classes are defined in the header file fstream.h, the header file should be included as part of all the programs, which deal with files, with the preprocessor directive #include <fstream.h>. Once the header file fstream.h is included, we don't require to include the file iostream.h since the preprocessor directive #include <iostream.h> is embedded in the file fstream.h itself. The facility provided by each file-related class is given in Table 18.1.

![](img/bc211b2924a9211e08d4110028fe6150_542_0.png)

Fig. 18.1 Class hierarchy for file operations.

Table 18.1 File Related Classes and Their Purpose

| Class | Purpose |
|---|---|
| filebuf | It deals with the file buffers during reading and writing operations. It is derived from streambuf class. |
| fstreambase | It provides the facilities for file operations and consists of open() and close() member functions. It serves as a base class for both ifstream and ofstream and a virtual base class for fstream class. |
| ofstream | It provides file output facility and contains open() with default output mode. Inherits the member functions put(), write(), overloaded insertion operator <<, seekp() and tellp() from the class ostream. |
| ifstream | It provides file input facility and contains open() with default input mode. Inherits the member functions get(), getline(), read(), overloaded extraction operator >>, seekg() and tellg() from the class istream. |
| fstream | It provides both input and output facility. It is derived from both ifstream and ofstream classes. |

### 18.3 Types of Data Files (Text Files and Binary Files)

Depending on how data are stored and retrieved, the files are classified into two types: (a) Text files, (b) Binary files. In a text file, data are stored as ASCII values. Strings and characters are stored as ASCII values. Even the numeric data also are stored as ASCII values only, each digit occupying one byte of memory space. For example, the value 23456 is stored in five bytes of memory space. Data in a text file is organized into lines with new-line characters as the terminators. Any text editor can be used to see the contents of the file.

Whereas, in a binary file, exact copies of the memory contents are stored. Strings and characters are stored as binary data (eight-bit values) with no special meaning attached to any character including the null character `\0`, the string terminator. The numeric data are also stored as their binary equivalent. For example, the value 23456 occupies only two bytes of memory since its binary equivalent is stored. So a binary file is essentially a replica of the memory contents stored on the secondary storage devices.

### 18.4 Opening and Closing a Text File

An object of ofstream represents output file stream and it can be attached to a file to be opened for output (writing) purpose. An object of ifstream represents input file stream and it can be attached to a file to be opened for input (reading) purpose only. Whereas an object of fstream class can be attached to a file to be opened for both input and output purposes.

Opening a file, irrespective of the purpose, basically establishes the linkage between a file stream object and the name of a file (to be remembered by the underlying operating system). Once the linkage is established, we can use the object to manipulate the contents of the file.

Opening a file can be accomplished in two ways: (a) By using the constructor (b) By using the open() member function.

**By using the constructor:** The syntax of opening a file for output purpose only using an object of ofstream class and the constructor is as follows:

```
ofstream ofstream_object("filename");
```

ofstream_object is an object of type ofstream and "filename" is any valid name of a file to be opened for output purpose only.

#### EXAMPLE

```
ofstream fout("text.dat");
```

fout is declared to be an object of ofstream type and it is made to represent the file text.dat opened for output purpose only.

The syntax of opening a file for input purpose only using an object of type ifstream class and the constructor is as follows:

```
ifstream ifstream_object("filename");
```

ifstream_object is an object of type ifstream and "filename" is any valid name of a file to be opened for input purpose only.
