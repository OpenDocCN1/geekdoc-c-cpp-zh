The iomanip.h header file should be included in a program in order to use the setfill() manipulator.

You have learned about the basic and formatted I/O functions where the data provided by a user persists as long as the program is in execution. C++ also supports the mechanisms to store the data for the future use. Let's understand how a C++ program interacts with the text files in order to make the data persistent.

# 2.12 Working with Text Files in C++

A header file fstream.h is included in C++ compiler to allow a C++ program to work with the text files. There are two classes fstream and ofstream, included in the fstream.h file, whose objects allows a programmer to read and write data from and to a text file. To read the data from a text file, an ifstream object is declared and provided the location of the text file that is to be read is shown in the following syntax:

```
ifstream fin("abc.txt");
```

In order to store the data read from a text file, you need to declare a character array in which the data read is saved. Now, you are required to read the data from the file, using the ifstream object and extraction operator >>, just as you use >> operator with the cin object. The following code snippet shows reading and storing the data read from a file:

```
char str[60];
fin>>str;
```

Similarly, to write the data to a text file first you are required to create an ofstream object. During creation of the ofstream object, you are required to provide the location of the text file where the data is to be written. In case, the text file on which data is to be written does not exists a new text file is created. Similar to reading data from a file, you are required to use the ofstream object along with the insertion operator as shown in the following code snippet:

```
ofstream fout("filetowrite.txt");
fout<<"you are writing a text file";
```

You should note that the ofstream object after use is required to be close using its close() method, as shown in the following syntax:

```
fout.close();
```

Let's create a program, named UsingTex.cpp, that reads data from a text file and writes data to another text file. Listing 81 shows the code of the UsingTex.cpp file ( you can find the UsingTex.cpp file on the CD in the codechapter 2 folder):

# Listing 81: Showing the UsingTex.cpp File

```
#include <iostream.h>
#include <fstream.h>
void main()
{
char str[100];
```