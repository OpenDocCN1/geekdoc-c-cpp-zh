# The File Stream Classes

The ifstream, ofstream, and fstream classes are very similar. All three have a default constructor that allows instances of the class to be created:

```
ifstream inFile;
ofstream outFile;
fstream inoutFile;
```

These classes have an open member function that is used to open a disk file and connect it to the stream object so the program can read or write the file. They also have a close member function that is used to sever the connection when the program is done using the file:

```
void open(const char *filename);
void close();
```

Open files use resources in the operating system, so it is important to close files as soon as you are done using them. Also, data that your program writes to the file stream object is often buffered within the operating system and is not immediately written to disk. When you close the file, the operating system writes this data to the disk in a process known as flushing the buffer. Closing the file will ensure that buffered data is not lost in the event of a power failure or some other circumstances that causes your program to terminate abnormally.

The fstream class combines in itself the capabilities of both ifstream and ofstream. Therefore, fstream has every member function and operator possessed by those two classes. In particular, you can use the extraction operator >> and the insertion operator << to read and write data on fstream objects.

By default, ifstream objects open files for input, ofstream objects open files for output, and fstream objects open files for both input and output. Program 13-1 gives a simple (albeit not very useful) example of using an fstream object to open a file for both reading and writing. It opens the file, reads and prints its contents, and then writes the word “Hello” at the end of the file. If you start with an empty file named “inout.txt,” repeated execution of this program will result in the word “Hello” being added to the file each time the program is run.

# Program 13-1

```
//This program demonstrates reading and writing
//to a file through an fstream object.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   fstream inoutFile;
   string word; // Used to read a word from the file
(program continues)
```