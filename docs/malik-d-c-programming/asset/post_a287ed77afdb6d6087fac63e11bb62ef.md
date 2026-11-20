
```cpp
//read the data at location 0 in the file
inFile.read(reinterpret_cast<char *> (&st),
            sizeof(st));              //Line 24
while (inFile)                        //Line 25
{
    if (st.ID != 0)                   //Line 26
        printStudentData(st);         //Line 27
                                      //Line 27
    //read the data at the current reading position
    inFile.read(reinterpret_cast<char *> (&st), //Line 28
                sizeof(st));
};                                    //Line 29
return 0;
}

void printStudentData(const studentType& student)
{
    cout << left << setw(3) << student.ID
         << setw(16) << student.firstName
         << setw(16) << student.lastName
         << right << setw(10) << student.GPA
         << endl;
}
```

## Sample Run:

| ID | First Name | Last Name | Current GPA |
|---|---|---|---|
| 2 | Sheila | Duffy | 4.00 |
| 10 | Ajay | Kumar | 3.60 |
| 12 | Ashley | White | 3.90 |
| 16 | Tonya | Pitts | 2.40 |
| 23 | Rita | Gupta | 3.40 |
| 34 | Brad | Smith | 3.50 |
| 36 | Salma | Quade | 3.90 |
| 41 | Steve | Sharma | 3.50 |
| 45 | Sheila | Robinson | 2.50 |
| 56 | Lisa | Johnson | 2.90 |
| 67 | Jose | Ramey | 3.80 |
| 75 | Jennifer | Ackerman | 4.00 |

The data in the file studentData.txt is as follows:

```
12 Ashley White 3.9
34 Brad Smith 3.5
56 Lisa Johnson 2.9
45 Sheila Robinson 2.5
23 Rita Gupta 3.4
10 Ajay Kumar 3.6
67 Jose Ramey 3.8
2 Sheila Duffy 4.0
16 Tommy Pitts 2.4
36 Salma Quade 3.9
75 Jennifer Ackerman 4.0
41 Steve Sharma 3.5
```

## Naming Conventions of Header Files in ANSI/ISO Standard C++ and Standard C++

The programs in this book are written using ANSI/ISO Standard C++. As indicated in Chapter 1, there are two versions of C++—ANSI/ISO Standard C++ and Standard C++. For the most part, these two versions are the same. The header files in Standard C++ have the extension .h, while the header files in ANSI/ISO Standard C++ have no extension. Moreover, the names of certain header files, such as math.h, in ANSI/ISO Standard C++ start with the letter c. The language C++ evolved from C. Therefore, certain header files—such as math.h, stdlib.h, and string.h—were brought from C into C++. The header files—such as iostream.h, iomanip.h, and fstream.h—were specially designed for C++. Recall that when a header file is included in a program, the global identifiers of the header file also become the global identifiers of the program. In ANSI/ISO Standard C++, to take advantage of the namespace mechanism, all of the header files were modified so that the identifiers are declared within a namespace. Recall that the name of this namespace is std.

In ANSI/ISO Standard C++, the extension .h of the header files that were specially designed for C++ was dropped. For the header files that were brought from C into C++, the extension .h was dropped and the names of these header files start with the letter c. Following are the names of the most commonly used header files in Standard C++ and ANSI/ISO Standard C++:

| Standard C++ Header File Name | ANSI/ISO Standard C++ Header File Name |
| :--- | :--- |
| assert.h | cassert |
| ctype.h | cctype |
| float.h | cfloat |
| fstream.h | fstream |
| iomanip.h | iomanip |
| iostream.h | iostream |
| limits.h | climits |
| math.h | cmath |
| stdlib.h | cstdlib |
| string.h | cstring |

To include a header file, say, iostream, the following statement is required:

```
#include <iostream>
```

Furthermore, to use identifiers, such as cin, cout, endl, and so on, the program should use either the statement:

```
using namespace std;
```

or the prefix std:: before the identifier.

![](img/aa84ba351d82a9d82a66bc1df372151c_1643_0.png)

## APPENDIX F HEADER FILES

The C++ standard library contains many predefined functions, named constants, and specialized data types. This appendix discusses some of the most widely used library routines (and several named constants). For additional explanation and information on functions, named constants, and so on, check your system documentation. The names of the Standard C++ header files are shown in parentheses.

### Header File cassert (assert.h)

The following table describes the function assert. Its specification is contained in the header file cassert (assert.h).

| assert(expression) | expression is any int expression; expression is usually a logical expression | • If the value of expression is nonzero (true), the program continues to execute.<br>• If the value of expression is 0 (false), execution of the program terminates immediately. The expression, the name of the file containing the source code, and the line number in the source code are displayed. |

> **NOTE** To disable all of the `assert` statements, place the preprocessor directive `#define NDEBUG` before the directive `#include <cassert>`.

### Header File cctype (ctype.h)

The following table shows various functions from the header file cctype (ctype.h).

| Function Name and Parameters | Parameter(s) Types | Function Return Value |
|---|---|---|
| isalnum(ch) | ch is a char value | Function returns an int value as follows: • If ch is a letter or a digit character, that is ('A'-'Z', 'a'-'z', '0'-'9'), it returns a nonzero value (true) • 0 (false), otherwise |
| iscntrl(ch) | ch is a char value | Function returns an int value as follows: • If ch is a control character (in ASCII, a character value 0-31 or 127), it returns a nonzero value (true) • 0 (false), otherwise |
| isdigit(ch) | ch is a char value | Function returns an int value as follows: • If ch is a digit ('0'-'9'), it returns a nonzero value (true) • 0 (false), otherwise |
| islower(ch) | ch is a char value | Function returns an int value as follows: • If ch is lowercase ('a'-'z'), it returns a nonzero value (true) • 0 (false), otherwise |
| isprint(ch) | ch is a char value | Function returns an int value as follows: • If ch is a printable character, including blank (in ASCII, ' ' through '~'), it returns a nonzero value (true) • 0 (false), otherwise |
| ispunct(ch) | ch is a char value | Function returns an int value as follows: • If ch is a punctuation character, it returns a nonzero value (true) • 0 (false), otherwise |
| isspace(ch) | ch is a char value | Function returns an int value as follows: • If ch is a whitespace character (blank, newline, tab, carriage return, form feed), it returns a nonzero value (true) • 0 (false), otherwise |
| `isupper(ch)` | `ch` is a `char` value | Function returns an `int` value as follows:<br>• If `ch` is an uppercase letter (`'A'-'Z'`), it returns a nonzero value (true)<br>• 0 (false), otherwise |
| `tolower(ch)` | `ch` is a `char` value | Function returns an `int` value as follows:<br>• If `ch` is an uppercase letter, it returns the ASCII value of the lowercase equivalent of `ch`<br>• ASCII value of `ch`, otherwise |
| `toupper(ch)` | `ch` is a `char` value | Function returns an `int` value as follows:<br>• If `ch` is a lowercase letter, it returns the ASCII value of the uppercase equivalent of `ch`<br>• ASCII value of `ch`, otherwise |

### Header File cfloat (float.h)

In Chapter 2, we listed the largest and smallest values belonging to the floating-point data types. We also remarked that these values are system dependent. These largest and smallest values are stored in named constants. The header file cfloat contains many such named constants. The following table lists some of these constants.

| Named Constant | Description |
| :--- | :--- |
| `FLT_DIG` | Approximate number of significant digits in a `float` value |
| `FLT_MAX` | Maximum positive `float` value |
| `FLT_MIN` | Minimum positive `float` value |
| `DBL_DIG` | Approximate number of significant digits in a `double` value |
| `DBL_MAX` | Maximum positive `double` value |
| `DBL_MIN` | Minimum positive `double` value |
| `LDBL_DIG` | Approximate number of significant digits in a `long double` value |
| `LDBL_MAX` | Maximum positive `long double` value |
| `LDBL_MIN` | Minimum positive `long double` value |
