
Command-line arguments are given after the name of a program and are passed in to the program from the operating system:

```
C:\my_program\my_program.exe arg1 arg2
```

Command line arguments are passed directly into your main function—to use command line arguments, you must provide the full declaration of the main function (previously all the main functions we've seen have had an empty argument list). In fact, main takes two parameters: one parameter is the number of command line arguments, and the other parameter is a full list of all of the command line arguments.

The full declaration of main looks like this:

```
int main (int argc, char *argv[])
```

The integer, argc, is the argument count. It is the number of arguments passed into the program from the command line, including the name of the program. You might wonder why you have not needed to include these arguments in every program; the answer is simply that if you don't put them in, the compiler ignores the fact that they are passed in to the function.

The array of character pointers is the listing of all the arguments. argv[ 0 ] is the name of the program, or an empty string if the name is not available. After that, every element number less than argc is a command line argument. You can use each argv element just like a string. argv[ argc ] is a NULL pointer.

Let's look at an example program that takes a command line argument—in this case, a program that takes the name of a file and outputs the entire text of it onto the screen.

```
#include <fstream>
#include <iostream>
using namespace std;
int main (int argc, char *argv[])
{
    // argc should be 2 for correct execution, the program name
    // and the filename
    if ( argc != 2 )
    {
        // when printing out usage instructions, you can use
        // argv[ 0 ] as the file name
        cout << "usage: " << argv[ 0 ] << " <filename>" << endl;
    }
    else
    {
        // We assume argv[ 1 ] is a filename to open
        ifstream the_file ( argv[ 1 ] );
        // Always check to see if file opening succeeded
        if ( !the_file.is_open() )
        {
            cout << "Could not open file " << argv[ 1 ] << endl;
            return 1;
        }
}
char x;
// the_file.get( x ) reads the next character from the file
// into x, and returns false if the end of the file is hit
// or if an error occurs
while ( the_file.get( x ) )
{
    cout << x;
} // the_file is closed implicitly here by its destructor
}
Sample Code 70: cat.cpp
```

This program uses the full function declaration of main to access the command line parameters. First it checks to ensure the user provided a file name. The program then checks to see if the file is valid by trying to open it. If the file is valid, it is opened--if not, the program reports an error to the user. If the file is opened successfully, then it prints out each character of the file onto the screen.

## Dealing with numeric command line arguments

If you wish to take a command line parameter and use it as a number, you can do so by reading it as a string and calling the atoi function (atoi stands for ASCII to integer). The atoi function takes a char * and returns the integer represented by the string, and you must include the cstdlib header to use it. For example, this program reads a command line argument, converts it to a number, and prints the square of that number:

```
#include <cstdlib>
#include <iostream>
using namespace std;
int main ( int argc, char *argv[] )
{
    if ( argc != 2 )
    {
        // when printing out usage instructions, you can use
        // argv[ 0 ] as the file name
        cout << "usage: " << argv[ 0 ] << " <number>" << endl;
    }
    else
    {
        int val = atoi( argv[ 1 ] );
        cout << val * val;
    }
    return 0;
}
Sample Code 71: atoi.cpp
```

## Binary file I/O

So far we've seen how to work with files that contain textual data; now let's turn our attention to working with binary files, which are often used for maximal efficiency. Binary files require different programming techniques than text files. Now, don't be confused--every single file on your system is stored in binary. But in many cases, the file is written in a way that the user can read. For example, C++ source files are filled entirely with characters that a basic text editor can read. This kind of file, where every byte of the file is part of a character that can be read, is called a text file.

However, not all files contain just text. Some files are made up of bytes that are not printable characters. Instead, these files are just raw binary data from one or more data structures that have been written directly to disk.

For example, let's say that you have a structure that represents a player:

```
struct player
{
    int age;
    int high_score;
    string name;
};
```

If you were to write this structure into a file, you'd have two options for how to do it. First, we could record age and high_score as text fields, along with name, so that our file could be opened in notepad. It might look like this:

```
19
120000
Tom
```

This representation takes 6 characters to represent the high score. As we have learned, a character takes one byte to store, which means storing the high score will take 6 bytes. But the high score is an integer, and an integer usually is only 4 bytes (on a 32-bit system), so shouldn't we only need 4 bytes to store it? The answer is yes! But if we were to write the number out using only 4 bytes, we can no longer open up the file in a text editor and see the actual number. Why? Because when we write 120000 into the file as a string of characters, it is encoded so that each character uses a byte to store the actual digit as a character. When you put the number into the file directly, the bytes are not encoded into characters at all. So you now have the four bytes that make up an integer written into the file. If a text editor reads the file, it will treat the 4 bytes as 4 characters, but the characters it prints will have no relation to the number we are showing! The result will be meaningless because we're encoding the file differently.

Binary file formats use less space. In the example above, we saw that storing the number 120000 in characters takes 50% more space than using the binary representation. You can imagine that this could have a big impact if you're sending data over a network, or if your hard drive isn't very fast or big. On the other hand, binary files are more difficult to look at and understand—you can't just open up a binary file in a text editor to see what data is inside it. File format designers face a tradeoff between creating efficient formats and creating formats that any human can understand and modify. Text-based markup languages like XML are often used to create file formats that take up more space, but that are very easy for a human to understand.

When space is an issue, processors are fast enough that it is possible to use compression technologies like ZIP to reduce the space required while maintaining an otherwise text-based file after it has been unzipped. Since it is very easy to unzip a file, these files are still easy for humans to work with, while being much smaller than the uncompressed text file would be.

Binary files are still common, however—many existing file formats are binary, and many file formats really must be binary—anything that stores images, video or audio doesn't have a meaningful, full fidelity textual representation. And when maximal performance or space saving is necessary, binary files still win out—for example, in Office 2007 Microsoft introduced new file formats that were based on XML inside of a ZIP file. But they also added one binary format for Excel (.xlsb) for users who needed maximal performance. In other words, binary files are here to stay, and any time you need to design a file format, you must evaluate the trade-offs between easier implementation and representation (text based formats) versus performance and size (binary formats).

So, you might ask, how do you actually work with a binary file?

## Working with binary files

Step one is to open a file in binary mode:

```
ofstream a_file( "test.bin", ios::binary );
```

Once the file is open, you can't use the input and output functions we've used before—we'll need to use functions that are specific to working with binary data. We need to write bytes directly into the file from a block of memory. The method that we will use is called write, and it takes a pointer to a block of memory and the size of memory to write into the file. The pointer type is a char*, but your data doesn't have to be characters. So why are we using a char? In C++, the way to work with individual bytes is to use a single byte variable, the char, or a pointer to a series of bytes, the char*. When you want write a literal series of bytes to a file, you need to provide a char* in order to put individual bytes into the file. In order to write an integer to the file, we want to treat it as a series of bytes, char*, and pass that pointer to a method that will write the bytes from memory directly into the file. To do that, the write method will write out each character, each byte, one by one, in order. For example, suppose you have the number 255. In memory, this is represented by the byte 0xFF (255 in hex). If you have an integer that stores the byte 0xFF, it will look like this in memory:

```
0x000000FF
```

Or, byte for byte,

```
00 00 00 FF
```

To write an integer into a file, we need a way of referring directly to this set of bytes. That's why we use a char*: it isn't for its ability to represent ASCII characters; it's for its ability to work with bytes.

We will also need a way to tell the compiler that it should treat our data as though it were an array of characters.

## Converting to char*

So how do we tell the compiler to treat a variable as a pointer to a char, rather than a pointer to its true type? Asking the compiler to treat a variable as a different type is called typecasting. A typecast tells the compiler—"no, really, I know what I'm doing; I really want this variable to be used this way". We want to treat a variable as a series of individual bytes, so we need to use a cast in order to force the compiler to give you access to each individual byte.

The two most basic typecasts are static_cast and reinterpret_cast. A static_cast is used
