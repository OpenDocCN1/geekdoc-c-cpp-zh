
```
char dummy;
cin.get(string1, 81);
cin.get(dummy); // Consume newline before next *get*
cin.get(string2, 81);
```

The first function call reads characters up to, but not including, the `\n`. If the input of dummy were omitted, then the input of string2 would read no characters because `\n` would immediately be the first character waiting in the stream.

Finally, the ignore function can be useful in conjunction with the get function. The statement cin.ignore(200, `\n`); says to skip at most 200 input characters but stop if a newline was read. (The newline character is consumed by this function.) If a program inputs a long string from the user but only wants to retain the first four characters of the response, here is one way to do it:

```
char response[5]; // Room for 4 characters plus `\0`
cin.get(response, 5); // Input at most 4 characters
cin.ignore(100, `\n`); // Skip remaining chars up to and including `\n`
```

The value 100 in the last statement is arbitrary. Any “large enough” number will do.

| Statement | Skips Leading Whitespace? | Stops Reading When? |
|---|---|---|
| cin >> inputStr; | Yes | At the first trailing whitespace character (which is not consumed) |
| cin.get(inputStr, 21); | No | When either 20 characters are read or `\n` is encountered (which is not consumed) |

Certain library functions and member functions of system-supplied classes require C strings as arguments. An example is the ifstream class member function named open. To open a file, we pass the name of the file as a C string, either a constant or a variable:

```
ifstream file1;
ifstream file2;
char fileName[51]; // Max. 50 characters plus '\0'
file1.open("students.dat");
cin.get(fileName, 51); // Read at most 50 characters
cin.ignore(100, '\n'); // Skip rest of input line
file2.open(fileName);
```

If our file name is contained in a **string** class object, we still can use the **open** function, *provided* we use the **string** class member function named **c_str** to convert the string to a C string:

```
string fileName;
cin >> fileName;
infile.open(fileName.c_str());
```

Comparing these two code segments, you can observe a major advantage of the **string** class over C strings: A string in a **string** class object has unbounded length, whereas the length of a C string is bounded by the array size, which is fixed at compile time.

## H.3 C String Library Routines

Through the header file **cstring**, the C++ standard library provides a large assortment of C string operations. In this section, we discuss three of these library functions: **strlen**, which returns the length of a string; **strcmp**, which compares two strings using the relations less-than, equal, and greater-than; and **strcpy**, which copies one string to another. Here is a summary of **strlen**, **strcmp**, and **strcpy**:

| Header File | Function | Function Value | Effect |
|---|---|---|---|
| <cstring> | strlen(str) | Integer length of str (excluding '\0') | Computes length of str |
| <cstring> | strcmp(str1, str2) | An integer < 0, if str1 < str2 | Compares str1 and str2 |
| | | The integer 0, if str1 = str2 | |
| | | An integer > 0, if str1 > str2 | |
| <cstring> | strcpy(toStr, fromStr) | Base address of toStr (usually ignored) | Copies fromStr (including '\0') to toStr, overwriting what was there; toStr must be large enough to hold the result |

The **strlen** function is similar to the **StrLength** function we wrote earlier. It returns the number of characters in a C string prior to the terminating '\0'. Here's an example of a call to the function:

```
#include <cstring>
char subject[] = "Computer Science";
cout << strlen(subject); // Prints 16
```

The strcpy routine is important because aggregate assignment with the = operator is not allowed on C strings. In the following code fragment, we show the wrong way and the right way to perform a string copy.

```
#include <cstring>
char myStr[100];
myStr = "Abracadabra"; // No
strcpy(myStr, "Abracadabra"); // Yes
```

In strcpy's argument list, the destination string is the one on the left, just as an assignment operation transfers data from right to left. It is the caller's responsibility to make sure that the destination array is large enough to hold the result.

The strcpy function is technically a value-returning function; it not only copies one C string to another, but also returns as a function value the base address of the destination array. The reason why the caller would want to use this function value is not at all obvious, and we don't discuss it here. Programmers nearly always ignore the function value and simply invoke strcpy as if it were a void function (as we did above). You may wish to review the Background Information box in Chapter 9 entitled “Ignoring a Function Value.”

The strcmp function is used for comparing two strings. The function receives two C strings as parameters and compares them in lexicographic order (the order in which they would appear in a dictionary)—the same ordering used in comparing string class objects. Given the function call strcmp(str1, str2), the function returns one of the following int values: a negative integer, if str1 < str2 lexicographically; the value 0, if str1 = str2; or a positive integer, if str1 > str2. The precise values of the negative integer and the positive integer are unspecified. You simply test to see if the result is less than 0, or greater than 0.

Here is an example:

```
if (strcmp(str1, str2) < 0) // If str1 is less than str2 . . .
```

We have described only three of the string-handling routines provided by the standard library. These three are the most commonly needed, but there are many more. If you are designing or maintaining programs that use C strings extensively, you should read the documentation on strings for your C++ system.

## H.4 String Class or C Strings?

When working with string data, should you use a class like string, or should you use C strings? From the standpoints of clarity, versatility, and ease of use, there is no contest. Use a string class. The standard library string class provides strings of unbounded length, aggregate assignment, aggregate comparison, concatenation with the + operator, and so forth.

However, it is still useful to be familiar with C strings. Among the thousands of software products currently in use that are written in C and C++, most (but a declining percentage) use C strings to represent string data. In your next place of employment, if you are asked to modify or upgrade such software, understanding C strings is essential.

## Appendix I C++ char Constants

In C++, char constants come in two different forms. The first form is a single printable character enclosed by apostrophes (single quotes): 'A' '8' ')' '+' Notice that we said printable character. Character sets include both printable characters and control characters (or nonprintable characters). Control characters are not meant to be printed. In the early days of computing, including the period when the C language was first developed, the primary interface to the computer was often a very simple printer or display screen. Control characters were used to direct the actions of the screen, printer, and other hardware devices. With modern graphical user interfaces, the control mechanisms are more complex, and their coverage is beyond the scope of this text. However, C++ (and C) still preserve the simpler interface in the form input and output to a console window, or terminal program, that simulates the old-style hardware.

If you look at the listing of the ASCII character set in Appendix E, you will see that the printable characters are those with integer values 32–126. The remaining characters (with values 0–31 and 127) are nonprinting control characters.

To accommodate control characters, C++ provides a second form of char constant: the escape sequence. An escape sequence is one or more characters preceded by a backslash (\), for example, the escape sequence \n represents the newline character. Here is the complete description of the two forms of char constant in C++: 1. A single printable character—except an apostrophe (') or backslash (\)—enclosed by apostrophes.
