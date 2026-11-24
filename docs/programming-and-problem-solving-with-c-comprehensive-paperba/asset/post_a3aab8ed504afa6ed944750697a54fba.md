
## C.9 The Header File string

This header file supplies a programmer-defined data type (specifically, a class) named string. Associated with the string type are a data type string::size_type and a named constant string::npos, defined as follows:

| string::size_type | An unsigned integer type related to the number of characters in a string |
|---|---|
| string::npos | The maximum value of type string::size_type |

There are dozens of functions associated with the string type. Below are several of the most important ones. In the descriptions, s is assumed to be a variable (an object) of type string.

s.c_str()
Arguments: None
Function return value: The base address of a C string (null-terminated char array) corresponding to the characters stored in s

s.find(arg)
Argument: An expression of type string or char, or a C string (such as a literal string)
Function return value: A value of type string::size_type that gives the starting position in s where arg was found. If arg was not found, the return value is string::npos.
Note: Positions of characters within a string are numbered starting at 0.

getline(inStream, s)
Arguments: An input stream inStream (of type istream or ifstream) and a string object s
Effect: Characters are input from inStream and stored into s until the newline character is encountered. (The newline character is consumed but not stored into s.)
Function return value: Although the function technically returns a value (which we do not discuss here), programmers usually invoke the function as though it were a void function.

s.length()
Arguments: None
Function return value: A value of type string::size_type that gives the number of characters in the string

s.size()
Arguments: None
Function return value: The same as s.length()

s.substr(pos, len)
Arguments:
Two unsigned integers, pos and len, representing a position and a length. The value of pos must be less than s.length().
Function return value:
A temporary string object that holds a substring of at most len characters, starting at position pos of s. If len is too large, it means "to the end" of the string in s.
Note:
Positions of characters within a string are numbered starting at 0.

## C.10 The Header File sstream

This header file supplies various classes derived from iostream that enable the user to apply stream-like operations to strings instead of files. In this text, we use only the ostrstream class, which enables us to convert numeric types to formatted string values. We can apply the insertion operator (<<) to an ostrstream object to append values to it, and then read back its contents in string form, using the str member function. In the following, oss is an ostrstream object.

- **ostringstream()**
  - Argument: None
  - Return value: An empty ostrstream object
- **ostringstream(arg)**
  - Argument: A string
  - Return value: An ostrstream object initialized to the argument string
- **Left argument:** An ostrstream object
- **Right argument:** An expression that can be converted to a string, including output manipulators.
- **Return value:** An ostrstream object
- **Evaluated:** Left to right
- **oss.str()**
  - Argument: None
  - Return value: A string containing whatever has been appended to oss
- **oss.str(arg)**
  - Argument: A string
  - Effect: Assigns the value of the argument to oss. Using the empty string as the argument effectively sets the content of the ostrstream object to empty.

## Appendix D Using This Book with a Prestandard Version of C++

### D.1 Standard Header Files and Namespaces

Historically, the standard header files in both C and C++ had file names ending in .h (meaning "header file"). Certain header files—for example, iostream.h, fstream.h, and fstream.h—related specifically to C++. Others, such as math.h, stddef.h, stdlib.h, and string.h, were carried over from the C standard library and were available to both C and C++ programs. When you used an #include directive such as

```
#include <math.h>
```

near the beginning of your program, all identifiers declared in math.h were introduced into your program in global scope (as discussed in Chapter 8). With the advent of the namespace mechanism in ISO/ANSI standard C++ (see Chapter 2 and, in more detail, Chapter 8), all of the standard header files were modified so that identifiers are declared within a namespace called std. In standard C++, when you #include a standard header file, the identifiers therein are not automatically placed into global scope.

To preserve compatibility with older versions of C++ that still need the original files iostream.h, math.h, and so forth, the new standard header files are renamed as follows: The C++-related header files have the .h removed, and the header files from the C library have the .h removed and the letter c inserted at the beginning. Here is a list of the old and new names for some of the most commonly used header files.

| Old Name | New Name |
|---|---|
| iostream.h | iostream |
| iomanip.h | iomanip |
| fstream.h | fstream |
| strstream.h | strstream |
| ctype.h | cctype |
| float.h | cfloat |
| limits.h | climits |
| math.h | cmath |
| stddef.h | cstddef |
| stdlib.h | cstdlib |
| string.h | cstring |

Be careful: The last entry in the list above refers to the C language concept of a string and is unrelated to the string type defined in the C++ standard library.

If you are working with a prestandard compiler that does not recognize the new header file names or namespaces, simply substitute the old header file names for the new ones as you encounter them in the book. For example, where we have written

```
#include <iostream>
using namespace std;
```

you would write

```
#include <iostream.h>
```

For compatibility, C++ systems are likely to retain both versions of the header files for some time to come.

### D.2 The fixed and showpoint Manipulators

Chapter 3 introduces five manipulators for formatting the output: endl, setw, fixed, showpoint, and setprecision. If you are using a prestandard compiler with the header file iostream.h, the fixed and showpoint manipulators may not be available.

In place of the following code shown in Chapter 3,

```
#include <iostream>
using namespace std;
cout << fixed << showpoint; // Set up floating-pt.
// output format
```

you can substitute the following code:

```
#include <iostream.h>
cout.setf(ios::fixed, ios::floatfield);
cout.setf(ios::showpoint);
```

These two statements employ some advanced C++ notation. Our advice is simply to use the statements just as you see them and not worry about the details. Here's the general idea. setf is a void function associated with the cout stream. (Note that the dot, or period, between cout and setf is required.) The first function call ensures that floating-point numbers are always printed in decimal form rather than scientific notation. The second function call specifies that the decimal point should always be printed, even for whole numbers. In other words, these two function calls accomplish the same effect as the fixed and showpoint manipulators.

Note: If your compiler complains about the syntax ios::fixed, ios::floatfield, or ios::showpoint, you may have to replace ios with ios_base as follows:

```
cout.setf(ios_base::fixed, ios_base::floatfield);
cout.setf(ios_base::showpoint);
```

### D.3 The bool Type

Before the ISO/ANSI C++ language standard, C++ did not have a bool data type. Some prestandard compilers implemented the bool type before the standard was approved, but others did not. If your compiler does not recognize the bool type, the following discussion will assist you in writing programs that are compatible with those in this book.

In versions of C++ without the bool type, the value 0 represents false, and any nonzero value represents true. It is customary in pre-standard C++ to use the int type to represent Boolean data:

```
int dataOK;
dataOK = 1; // Store "true" into dataOK
dataOK = 0; // Store "false" into dataOK
```

To make the code more self-documenting, many pre-standard C++ programmers define their own Boolean data type by using a typedef statement. This statement allows you to introduce a new name for an existing data type:

```
typedef int bool;
```
