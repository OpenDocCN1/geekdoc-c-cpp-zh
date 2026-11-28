
## 15.9 File Access

Streams can be used to access files. This section discusses the corresponding features provided.

### 15.9.1 File Stream Classes

The C++ standard library provides four class templates for which the following standard specializations are predefined:

- 1. The class template basic_istream<> with the specializations ifstream and wifstream is for read access to files ("input file stream").
- 2. The class template basic_ostream<> with the specializations ofstream and wofstream is for write access to files ("output file stream").
- 3. The class template basic_fstream<> with the specializations fstream and wfstream is for access to files that should be both read and written.
- 4. The class template basic_filebuf<> with the specializations filebuf and wfilebuf is used by the other file stream classes to perform the actual reading and writing of characters.

The classes are related to the stream base classes, as depicted in Figure 15.2, and are declared in the header file <fstream> as follows:

```
namespace std {
    template <typename charT,
              typename traits = char_traits<charT> >
    class basic_ifstream;
    typedef basic_ifstream<char>    ifstream;
    typedef basic_ifstream<wchar_t> wifstream;
    template <typename charT,
              typename traits = char_traits<charT> >
    class basic_ofstream;
    typedef basic_ofstream<char>    ofstream;
    typedef basic_ofstream<wchar_t> wofstream;
    template <typename charT,
              typename traits = char_traits<charT> >
    class basic_fstream;
    typedef basic_fstream<char>     fstream;
    typedef basic_fstream<wchar_t>  wfstream;
    template <typename charT,
              typename traits = char_traits<charT> >
    class basic_filebuf;
    typedef basic_filebuf<char>     filebuf;
    typedef basic_filebuf<wchar_t>  wfilebuf;
}
```

![](img/8a9501e41ef5a1a81950dd243b7e272b_820_0.png)

### Figure 15.2. Class Hierarchy of the File Stream Classes

Compared with the mechanism of C, a major advantage of the file stream classes for file access is the automatic management of files. The files are automatically opened at construction time and closed at destruction time. This is possible, of course, through appropriate definitions of corresponding constructors and destructors.

For streams that are both read and written, it is important to note that it is not possible to switch arbitrarily between reading and writing. Once you start to read or write a file you have to perform a seek operation, potentially to the current position, to switch from reading to writing or vice versa. The only exception to this rule is if you have read until end-of-file. In this case, you can continue writing characters immediately. Violating this rule can lead to all kinds of strange effects.

12 This restriction is inherited from C. However, it is likely that implementations of the standard C++ library make use of this restriction.

If a file stream object is constructed with a string or C-string as an argument, opening the file for reading and/or writing is attempted automatically. Whether this attempt was successful is reflected in the stream’s state. Thus, the state should be examined after construction.

The following program first opens the file fstream.out, writes the current character set — all characters for the values between 32 and 255 — into this file, and outputs its contents:

```
// io/fstream1.cpp
#include <string>        // for strings
#include <iostream>      // for I/O
#include <fstream>       // for file I/O
#include <iomanip>       // for setw()
#include <cstdlib>       // for exit()
using namespace std;

// forward declarations
void writeCharsetToFile (const string& filename);
void outputFile (const string& filename);

int main ()
{
    writeCharsetToFile("charset.out");
    outputFile("charset.out");
}

void writeCharsetToFile (const string& filename)
{   // open output file
    ofstream file(filename);

    // file opened?
    if (!file) {
        // NO, abort program
        cerr << "can't open output file \"" << filename << "\""
        << endl;
        exit(EXIT_FAILURE);
    }

    // write character set
    for (int i=32; i<256; ++i) {
        file << "value: " << setw(3) << i << " "
             << "char: " << static_cast<char>(i) << endl;
    }
}   // closes file automatically
```

```
void outputFile (const string& filename)
{
    // open input file
    ifstream file(filename);

    // file opened?
    if (! file) {
        // NO, abort program
        cerr << "can't open input file \"" << filename << "\""
             << endl;
        exit(EXIT_FAILURE);
    }

    // copy file contents to cout
    char c;
    while (file.get(c)) {
        cout.put(c);
    }
} // closes file automatically
```

In writeCharsetToFile(), the constructor of the class ofstream takes care of opening the file named by the given filename:
std::ofstream file(filename); // open file for writing

Unfortunately, before C++11, the file stream classes did not provide a constructor taking a string as argument. So, before C++11, you had to write:
std::ofstream file(filename.c_str()); // open file for writing before C++11

After this declaration, it is determined whether the stream is in a good state:
if (! file) {
    ...
}

If opening the stream was not successful, this test will fail. After this check, a loop prints the values 32 to 255 together with the corresponding characters.

In the function outputFile(), the constructor of the class ifstream opens the file for reading. Then the contents of the file are read and output characterwise.

At the end of both functions, the file opened locally is closed automatically when the corresponding stream goes out of scope. The destructors of the classes ifstream and ofstream take care of closing the file if it is still open at destruction time.

Instead of copying the file contents character by character, you could also output the whole contents in one statement by passing a pointer to the stream buffer of the file as an argument to operator <<:

```
std::cout << file.rdbuf();
See Section 15.14.3, page 846, for details.
```

### 15.9.2 Rvalue and Move Semantics for File Streams

Since C++11, file streams provide rvalue and move semantics. In fact, ostreams provide an output operator, and istreams provide an input iterator that accepts an rvalue reference for the stream. The effect is that you can now use temporarily created stream objects, and they behave as expected. For example, you can write to a temporarily created file stream:13

```
// io/fstream2.cpp
#include <iostream>
#include <fstream>
#include <string>
int main()
{
  // write string to a temporarily created file stream (since C++11)
  std::string s("hello");
  std::ofstream("fstream2.tmp") << s << std::endl;
  // write C-string to a temporarily created file stream
  // - NOTE: write a pointer value before C++11
  std::ofstream("fstream2.tmp", std::ios::app) << "world" << std::endl;
}
```

Since C++11, this writes "hello" and "world" to the file "fstream2.tmp". Before C++11, instead of the first output statement you had to write the following:

```
std::string s("hello");
std::ofstream os("fstream2.tmp");
os << s << std::endl;
```

Note that before C++11, the second output statement compiled but did something very unexpected: It wrote a pointer value to "fstream2.tmp". The reason for the old behavior was that the following member function was called (see Section 15.3.3, page 756):

```
ostream& ostream::operator<< (const void* ptr);
```

In addition, file streams now have move and swap semantics providing a move constructor, a move assignment operator, and swap(). So you can pass a file stream as argument or return a file stream from a function. For example, if a file should be used longer than the scope in which it was created,

13 Thanks to Daniel Krügler for providing this example.

you can return it as follows since C++11 (see Section 3.1.5, page 22, for details about returning values with move semantics):

```
std::ofstream openFile (const std::string& filename)
{
    std::ofstream file(filename);
    ...
    return file;
}
```

```
std::ofstream file;
file = openFile("xyz.tmp"); // use returned file stream (since C++11)
file << "hello, world" << std::endl;
```

Before C++11, you had to — and as an alternative you still can — allocate the file object on the heap and delete it later when it is no longer needed:

```
std::ofstream* filePtr = new std::ofstream("xyz.tmp");
...
delete filePtr;
```

For such a case, some smart pointer classes (see Section 5.2, page 76) should be used.

### 15.9.3 File Flags

A set of flags is defined in the class ios_base for precise control over the processing mode of a file (Table 15.33). These flags are of type openmode, which is a bitmask type similar to fmtflags.

| Flag | Meaning |
|---|---|
| in | Opens for reading (default for ifstream) |
| out | Opens for writing (default for ofstream) |
| app | Always appends at the end when writing |
| ate | Positions at the end of the file after opening ("at end") |
| trunc | Removes the former file contents |
| binary | Does not replace special characters |

Table 15.33. Flags for Opening Files

The flag binary configures the stream to suppress conversion of special characters or character sequences, such as end-of-line or end-of-file. In operating systems, such as Windows or OS/2, a line end in text files is represented by two characters (CR and LF). In normal text mode (binary is not set), newline characters are replaced by the two-character sequence, and vice versa, when reading or writing to avoid special processing. In binary mode (binary is set), none of these conversions take place.

The flag binary should always be used if the contents of a file do not consist of a character sequence but are processed as binary data. An example is the copying of files by reading the file to
