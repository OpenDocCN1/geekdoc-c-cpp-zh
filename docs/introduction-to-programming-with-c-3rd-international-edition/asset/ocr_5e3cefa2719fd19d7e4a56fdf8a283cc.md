# 13.11 How do you determine the state of I/O operations?

VideoNote Binary I/O

# 13.7 Binary I/O

The ios::binary mode can be used to open a file for binary input and output.

text file
binary file
why binary file?

So far, you have used text files. Files can be classified into text and binary. A file that can be processed (read, created, or modified) using a text editor such as Notepad on Windows or vi on UNIX is called a text file. All the other files are called binary files. You cannot read binary files using a text editor. They are designed to be read by programs. For example, the C++ source programs are stored in text files and can be read by a text editor, but the C++ executable files are stored in binary files and are read by the operating system.

text versus binary I/O

Although it is not technically precise and correct, you can envision a text file as consisting of a sequence of characters and a binary file as consisting of a sequence of bits. For example, the decimal integer 199 is stored as the sequence of three characters, '1', '9', '9', in a text file, and the same integer is stored as an integer C7 in a binary file, because decimal 199 equals hex C7 (199 = 12 * 16^1 + 7). The advantage of binary files is that they are more efficient to process than text files.

> Note
> Computers do not differentiate binary files and text files. All files are stored in binary format, and thus all files are essentially binary files. Text I/O is built upon binary I/O to provide a level of abstraction for character encoding and decoding.

ios::binary

Binary I/O does not require conversions. If you write a numeric value to a file using binary I/O, the exact value in the memory is copied into the file. To perform binary I/O in C++, you have to open a file using the binary mode ios::binary. By default, a file is opened in text mode. You used the << operator and put function to write data to a text file and the >> operator, get, and getline functions to read data from a text file. To read/write data from/to a binary file, you have to use the read and write functions on a stream.

write function

# 13.7.1 The write Function

The syntax for the write function is

```
streamObject.write(const char * s, int size)
```

which writes an array of bytes in the type char*. Each character is a byte.

fstream object
string
write data
close file

Listing 13.10 shows an example of using the write function.

# Listing 13.10 BinaryCharOutput.cpp

```
1 #include <iostream>
2 #include <fstream>
3 #include <string>
4 using namespace std;
5
6 int main()
7 {
8   fstream binaryIo("city.dat", ios::out | ios::binary);
9   string s = "Atlanta";
10  binaryIo.write(s.c_str(), s.size()); // Write s to file
11  binaryIo.close();
12 }
```