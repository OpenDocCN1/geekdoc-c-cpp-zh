
Section 15.11, page 810, for a detailed discussion about extending the standard I/O mechanism for your own types.

## Monetary and Time Values

Since C++11, it is possible to use manipulators to directly read or write monetary or time values.

For example, the following program allows you to write the current date and time and reads a new date:

```
// io/timemanipulator1.cpp

#include <iostream>
#include <iomanip>
#include <chrono>
#include <cstdlib>
using namespace std;

int main ()
{
    // process and print current date and time:
    auto now = chrono::system_clock::now();
    time_t t = chrono::system_clock::to_time_t(now);
    tm* nowTM = localtime(&t);
    cout << put_time(nowTM,"date: %x\ntime: %X\n") << endl;

    // read date:
    tm* date;
    cout << "new date: ";
    cin >> get_time(date,"%x"); // read date
    if (!cin) {
        cerr << "invalid format read" << endl;
    }
}
```

Before asking for a new date, the program might output:

```
date: 09/14/11
time: 11:08:52
```

The corresponding manipulators allow you to take international behavior into account. For details, see Section 16.4.3, page 890, for time manipulators; Section 16.4.2, page 882, for monetary manipulators; and Section 5.7, page 143, for the chrono library defining std::chrono::system_time.

## 15.4 State of Streams

Streams maintain a state. The state identifies whether I/O was successful and, if not, the reason for the failure.

### 15.4.1 Constants for the State of Streams

For the general state of streams, several constants of type iostate are defined to be used as flags (Table 15.3). The type iostate is a member of the class ios_base. The exact type of the constants is an implementation detail; in other words, it is not defined whether iostate is an enumeration, a type definition for an integral type, or an instantiation of the class bitset.

| Constant | Meaning |
| :--- | :--- |
| goodbit | Everything is OK; none of the other bits is set |
| eofbit | End-of-file was encountered |
| failbit | Error; an I/O operation was not successful |
| badbit | Fatal error; undefined state |

Table 15.3. Constants of Type iostate

The constant goodbit is defined to have the value 0. Thus, having goodbit set means that all other bits are cleared. The name goodbit may be somewhat confusing because it doesn't mean that any bit is set.

The difference between failbit and badbit is basically that badbit indicates a more fatal error:

- failbit is set if an operation was not processed correctly but the stream is generally OK. Normally, this flag is set as a result of a format error during reading. For example, this flag is set if an integer is to be read but the next character is a letter.
- badbit is set if the stream is somehow corrupted or if data is lost. For example, this flag is set when positioning a stream that refers to a file before the beginning of a file.

Note that eofbit normally happens with failbit because the end-of-file condition is checked and detected when an attempt is made to read beyond end-of-file. After reading the last character, the flag eofbit is not yet set. The next attempt to read a character sets eofbit and failbit because the read fails.

Some former implementations supported the flag hardfail. This flag is not supported in the standard.

These constants are not defined globally. Instead, they are defined within the class ios_base. Thus, you must always use them with the scope operator or with some object. For example:

```
std::ios_base::eofbit
```

Of course, it is also possible to use a class derived from ios_base. These constants were defined in the class ios in old implementations. Because ios is a type derived from ios_base and its use involves less typing, the use often looks like this:

```
std::ios::eofbit
```

These flags are maintained by the class basic_ios and are thus present in all objects of type basic_istream or basic_ostream. However, the stream buffers don't have state flags. One stream buffer can be shared by multiple stream objects, so the flags represent only the state of the stream as found in the last operation. Even this is the case only if goodbit was set prior to this operation. Otherwise, the flags may have been set by an earlier operation.

### 15.4.2 Member Functions Accessing the State of Streams

The current state of the flags can be determined by the member functions, as presented in Table 15.4.

| Member Function | Meaning |
|---|---|
| good() | Returns true if the stream is OK (goodbit is "set") |
| eof() | Returns true if end-of-file was hit (eofbit is set) |
| fail() | Returns true if an error has occurred (failbit or badbit is set) |
| bad() | Returns true if a fatal error has occurred (badbit is set) |
| rdstate() | Returns the currently set flags |
| clear() | Clears all flags |
| clear(state) | Clears all and sets state flags |
| setstate(state) | Sets additional state flags |

Table 15.4. Member Functions for Stream States

The first four member functions in Table 15.4 determine certain states and return a Boolean value. Note that fail() returns whether failbit or badbit is set. Although this is done mainly for historical reasons, it also has the advantage that one test suffices to determine whether an error has occurred.

In addition, the state of the flags can be determined and modified with the more general member functions. When clear() is called without parameters, all error flags, including eofbit, are cleared (this is the origin of the name clear):

```
// clear all error flags (including eofbit):
strm.clear();
```

If a parameter is given to clear(), the state of the stream is adjusted to be the state given by the parameter; that is, the flags set in the parameter are set for the stream, and the other flags are cleared. The only exception is that the badbit is always set if there is no stream buffer, which is the case if rdbuf() == 0 (see Section 15.12.2, page 820, for details).

The following example checks whether failbit is set and clears it if necessary:

```
// check whether failbit is set
if (strm.rdstate() & std::ios::failbit) {
    std::cout << "failbit was set" << std::endl;
}

// clear only failbit
strm.clear (strm.rdstate() & ~std::ios::failbit);
```

Streams can be configured to throw exceptions if certain flags are set with clear() or setstate() (see Section 15.4.4, page 762). Such streams always throw an exception if the corresponding flag is set at the end of the method used to manipulate the flags.

Note that you always have to clear error bits explicitly. In C, it was possible to read characters after a format error. For example, if scanf() failed to read an integer, you could still read the remaining characters. Thus, the read operation failed, but the input stream was still in a good state. This is different in C++. If failbit is set, each following stream operation is a no-op until failbit is cleared explicitly.

In general, the set bits reflect only what happened sometime in the past: If a bit is set after an operation, this does not necessarily mean that this operation caused the flag to be set. Instead, the flag might have been set before the operation. Thus, if it not known whether an error bit is set, you should call clear() before an operation is executed to let the flags tell you what went wrong. Note, however, that operations may have different effects after clearing the flags. For example, even if eofbit was set by an operation, this does not mean that after clearing eofbit the operation will set eofbit again. This can be the case, for example, if the accessed file grew between the two calls.

### 15.4.3 Stream State and Boolean Conditions

Two functions are defined for the use of streams in Boolean expressions (Table 15.5).

| Member Function | Meaning |
|---|---|
| operator bool() | Returns whether the stream has not run into an error (corresponds to !fail()) |
| operator !() | Returns whether the stream has run into an error (corresponds to fail()) |

Table 15.5. Stream Operators for Boolean Expressions

With operator bool(),8 streams can be tested in control structures in a short and idiomatic way for their current state:

8 Before C++11, the operator was declared as operator void*(), which could cause problems such as those described in Section 15.10.1, page 805.
