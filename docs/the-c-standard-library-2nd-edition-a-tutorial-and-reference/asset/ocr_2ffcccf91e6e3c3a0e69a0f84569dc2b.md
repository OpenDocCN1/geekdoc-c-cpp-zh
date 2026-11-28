file is encountered. Whether leading whitespace is skipped automatically can be controlled with the flag skipws (see Section 15.7.7, page 789).

Note that this behavior means that the string you read can become arbitrarily long. It is already a common error in C programs to assume that a string can be a maximum of 80 characters long. There is no such restriction. Thus, you must arrange for a premature termination of the input when the string is too long. To do this, you should always set the maximum length of the string to be read. This normally looks something like the following:

```
char buffer[81]; // >> 80 characters and '\0'
std::cin >> std::setw(81) >> buffer;
```

The manipulator setw() and the corresponding stream parameter are described in detail in Section 15.7.3, page 781.

The type string from the C++ standard library (see Chapter 13) grows as needed to accommodate a lengthy string. Rather than using char*, this is much easier and less error prone. In addition, strings provide a convenient function getline() for line-by-line reading (see Section 13.12.10, page 677). So, whenever you can, avoid the use of C-strings and use strings.

# Type void*

Operators << and >> also provide the possibility of printing a pointer and reading it back in again. An address is printed in an implementation-dependent format if a parameter of type void* is passed to the output operator. For example, the following statement prints the contents of a C-string and its address:

```
char* cstring = "hello";
std::cout << "string \"" << cstring << "\" is located at address: "
<< static_cast<void*>(cstring) << std::endl;
```

The result of this statement might appear as follows:

string "hello" is located at address: 0x10000018

It is even possible to read an address again with the input operator. However, note that addresses are normally transient. The same object can get a different address in a newly started program. A possible application of printing and reading addresses may be programs that exchange addresses for object identification or programs that share memory.

# Stream Buffers

You can use operators >> and << to read directly into a stream buffer and to write directly out of a stream buffer respectively. This is probably the fastest way to copy files by using C++ I/O streams. See Section 15.14.3, page 846, for examples.

# User-Defined Types

In principle, it is very easy to extend this technique to your own types. However, paying attention to all possible formatting data and error conditions takes more effort than you might think. See