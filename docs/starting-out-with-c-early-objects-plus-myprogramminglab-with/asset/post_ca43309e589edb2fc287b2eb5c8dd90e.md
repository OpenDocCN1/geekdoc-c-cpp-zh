
## 13. Digit Sums of Squares and Cubes

If you add up all the digits in 468, you get 4 + 6 + 8 = 18. The square and cube of 468 are 219024 and 102503232, respectively. Interestingly, if you add up the digits of the square or cube, you get 18 again. Are there other integers that share this property? Write a program that lists all positive integers k less than 1000 such that the three numbers k, k^2, and k^3 have digits that add up to the same number.

## 14. Dollar Amount Formatter

Modify Program 12-17 by adding a function

```
string dollarFormat(double amount)
```

that takes a dollar amount in numeric form and returns a string formatted in currency notation, with a $ sign and commas inserted at the appropriate locations. Test your function using suitable inputs.

## 15. Word Separator

Write a program that accepts as input a sentence in which all of the words are run together, but the first character of each word is uppercase. Convert the sentence to a string in which the words are separated by spaces and only the first word starts with an uppercase letter. For example the string “StopAndSmellTheRoses.” would be converted to “Stop and smell the roses.”

## 16. Pig Latin

Write a program that reads a sentence as input and converts each word to “Pig Latin.” In one version, to convert a word to Pig Latin you remove the first letter and place that letter at the end of the word. Then you append the string “ay” to the word. Here is an example:

English: I SLEPT MOST OF THE NIGHT

Pig Latin: IAY LEPTSAY OSTMAY FOAY HETAY IGHTNAY

## 17. I before e except after c

A friend of yours who is an educator is conducting research into the effectiveness of teaching the spelling rule “I before e except after c” to students. She wishes to analyze writing samples from two groups of students, only one of which was taught the rule. Write a program that will take a file containing a writing sample and print a list of all words in the file that contain at least one of the strings “ie” or “ei”. Write two versions of the program: one version should use the strstr function on C-strings, the other version should use only string class methods.

## 18. User Name

Write a program that queries its environment, determines the user’s login name, and then greets the user by name. For example, if the login name of the user is gcm, then the program prints

```
Hello, gcm
```

when it is executed.

## CHAPTER 13 Advanced File and I/O Operations

- 13.1 Input and Output Streams
- 13.2 More Detailed Error Testing
- 13.3 Member Functions for Reading and Writing Files
- 13.4 Binary Files
- 13.5 Creating Records with Structures
- 13.6 Random-Access Files
- 13.7 Opening a File for Both Input and Output
- 13.8 Online Friendship Connections Case Study: Object Serialization
- 13.9 Tying It All Together: File Merging and Color-Coded HTML

### 13.1 Input and Output Streams

**CONCEPT:** ifstream objects are used for file input, ofstream objects are used for file output, and fstream objects are used for both input and output.

An input stream is a sequence from which data can be read; an output stream is a sequence to which data can be written; and an input-output stream is a sequence of data that allows both reading and writing. The keyboard is the standard example of an input stream, and the monitor screen is the standard example of an output stream.

C++ provides various classes for working with streams. These include istream and ostream for standard input and output, ifstream, ofstream, and fstream for file IO; and istringstream and ostringstream for reading and writing strings. To read from the keyboard, you use cin, which is a predefined object of the istream class. To write to the screen, you use cout, a predefined object of the ostream class. In Chapter 5 you learned how to use an ifstream object to read a file and how to use an ofstream object to write to a disk file. In Chapter 12, you learned how to read and write in-memory string objects through the use of istringstream and ostringstream objects. In this chapter we will discuss the fstream class, which allows a file to be used for both input and output. We will also cover additional material related to output formatting, error testing, binary files, random access files, and data serialization.

#### The File Stream Classes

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

#### Program 13-1

```
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   fstream inoutFile;
   string word; // Used to read a word from the file
   // Open the file
   inoutFile.open("inout.txt");
   if (inoutFile.fail())
   {
      cout << "The file was not found." << endl;
      return 1;
   }
   // Read and print every word already in the file
   while (inoutFile >> word)
   {
      cout << word << endl;
   }
   // Clear end of file flag to allow additional file operations
   inoutFile.clear();
   // Write a word to the file and close the file
   inoutFile << "Hello" << endl;
   inoutFile.close();
   return 0;
}
```

Program Output (Sample)
Hello
Hello
Hello

In Program 13-1, the loop of lines 22–25 terminates only when the extraction operator fails to read the next word at the end of the file. File stream objects set a number of error flags whenever an input or output operation fails. Once an error flag is set, the stream will not allow further operations to be performed on it until the error flags have been cleared. The call to the clear function in line 28 clears these flags, allowing the statements in lines 31 and 32 to succeed.

#### File Open Modes

The open member function has an optional second parameter that specifies a file open mode:

```
void open(const char *filename, ios::openmode mode);
```

A file open mode is a setting that determines how the file can be used. The type openmode is defined in a stream-related class called ios. Values of this type are static constant members of the ios class. Each such value represents a flag or an option that can be set when the file is opened. Table 13-1 lists the mode flags together with their meanings.
