showed a table of the range of values for numeric data types in Chapter 3 on page 93. Be careful: The actual **range of values** of a numeric data type is machine dependent. The only constraints on the C++ compiler are the relative sizes of the ranges given earlier. Making an implicit assumption about the actual range in a particular program may cause portability problems when the program is run on another machine.

**Range of values** The interval within which values of a numeric type must fall, specified in terms of the largest and smallest allowable values.

Recall that the reserved word **unsigned** may precede the name of certain integral types—**unsigned char**, **unsigned short**, **unsigned int**, **unsigned long**. Values of these types are nonnegative integers with values from 0 through some machine-dependent maximum value. Although we rarely use unsigned types in this book, we include them in this discussion for thoroughness.

C++ systems provide the header file **climits**, from which you can determine the maximum and minimum values for your machine. This header file defines the constants **CHAR_MAX** and **CHAR_MIN**, **SHRT_MAX** and **SHRT_MIN**, **INT_MAX** and **INT_MIN**, and **LONG_MAX** and **LONG_MIN**. The unsigned types have a minimum value of 0 and maximum values defined by **UCHAR_MAX**, **USHRT_MAX**, **UINT_MAX**, and **ULONG_MAX**. To find out the values specific to your computer, you could print them out like this:

```
#include <climits>
using namespace std;
::
cout << "Max. long= " << LONG_MAX << endl;
cout << "Min. long= " << LONG_MIN << endl;
::
```

Code designed for portability should check these adjectives where needed within the program.

Likewise, the standard header file **cfloat** defines the constants **FLT_MAX** and **FLT_MIN**, **DBL_MAX** and **DBL_MIN**, and **LDBL_MAX** and **LDBL_MIN**. To determine the ranges of values for your machine, you could write a short program that prints out these constants.

We should note that the C++ standard adds header files called **limits.h** and **float.h** that also contain these definitions.

# Characters

Each computer uses a particular character set, the set of all possible characters