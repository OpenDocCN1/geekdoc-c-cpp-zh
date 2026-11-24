
## H.3 C String Library Routines

Through the header file <cstring>, the C++ standard library provides a large assortment of C string operations. In this section, we discuss three of these library functions: strlen, which returns the length of a string; strcmp, which compares two strings using the relations less than, equal, and greater than; and strcpy, which copies one string to another. Here is a summary of strlen, strcmp, and strcpy:

| Header File | Function | Function Value | Effect |
| :--- | :--- | :--- | :--- |
| <cstring> | strlen(str) | Integer length of str (excluding '\0') | Computes length of str |
| <cstring> | strcmp(str1, str2) | An integer < 0, if str1 < str2 | Compares str1 and str2 |
| | | The integer 0, if str1 == str2 | |
| | | An integer > 0, if str1 > str2 | |
| <cstring> | strcpy(toStr, fromStr) | Base address of toStr (usually ignored) | Copies fromStr (including '\0') to toStr, overwriting what was there; toStr must be large enough to hold the result |

The strlen function is similar to the Strlength function we wrote earlier. It returns the number of characters in a C string prior to the terminating '\0'. Here's an example of a call to the function:

```cpp
#include <cstring>

char subject[] = "Computer Science";

cout << strlen(subject); // Prints 16
```

The strcpy routine is important because aggregate assignment with the = operator is not allowed on C strings. In the following code fragment, we show the wrong way and the right way to perform a string copy.

```cpp
#include <cstring>

char myStr[100];

myStr = "Abracadabra"; // No
strcpy(myStr, "Abracadabra"); // Yes
```

In strcpy's argument list, the destination string is the one on the left, just as an assignment operation transfers data from right to left. It is the caller's responsibility to make sure that the destination array is large enough to hold the result.

The strcpy function is technically a value-returning function; it not only copies one C string to another, but also returns as a function value the base address of the destination array. The reason why the caller would want to use this function value is not at all obvious, and we don't discuss it here. Programmers nearly always ignore the function value and simply invoke strcmp as if it were a void function (as we did earlier). You may wish to review the Background Information box in Chapter 9 entitled “Ignoring a Function Value.”

The strcmp function is used for comparing two strings. The function receives two C strings as parameters and compares them in lexicographic order (the order in which they would appear in a dictionary)—the same ordering used in comparing string class objects. Given the function call strcmp(str1, str2), the function returns one of the following int values: a negative integer, if str1 < str2 lexicographically; the value 0, if str1 = str2; or a positive integer, if str1 > str2. The precise values of the negative integer and the positive integer are unspecified. You simply test to see if the result is less than 0, 0, or greater than 0. Here is an example:

```cpp
if (strcmp(str1, str2) < 0) // If str1 is less than str2 ...
```

We have described only three of the string-handling routines provided by the standard library. These three are the most commonly needed, but there are many more. If you are designing or maintaining programs that use C strings extensively, you should read the documentation on strings for your C++ system.

## H.4 String Class or C Strings?

When working with string data, should you use a class like string, or should you use C strings? From the standpoints of clarity, versatility, and ease of use, there is no contest. Use a string class. The standard library string class provides strings of unbounded length, aggregate assignment, aggregate comparison, concatenation with the + operator, and so forth.

However, it is still useful to be familiar with C strings. Among the thousands of software products currently in use that are written in C and C++, most (but a declining percentage) use C strings to represent string data. In your next place of employment, if you are asked to modify or upgrade such software, understanding C strings is essential.

## Appendix I C++ char Constants

In C++, char constants come in two different forms. The first form is a single printable character enclosed by apostrophes (single quotes):

```
'A' '8' ';' '+'
```

Notice that we said printable character. Character sets include both printable characters and control characters (or nonprintable characters). Control characters are not meant to be printed. In the early days of computing, including the period when the C language was first developed, the primary interface to the computer was often a very simple printer or display screen. Control characters were used to direct the actions of the screen, printer, and other hardware devices. With modern graphical user interfaces, the control mechanisms are more complex, and their coverage is beyond the scope of this text. However, C++ (and C) still preserve the simpler interface in the form input and output to a console window, or terminal program, that simulates the old-style hardware.

If you look at the listing of the ASCII character set in Appendix E, you will see that the printable characters are those with integer values 32–126. The remaining characters (with values 0–31 and 127) are nonprinting control characters.

To accommodate control characters, C++ provides a second form of char constant: the escape sequence. An escape sequence is one or more characters preceded by a backslash (\\), for example, the escape sequence \n represents the newline character. Here is the complete description of the two forms of char constant in C++:

- 1. A single printable character—except an apostrophe (') or backslash (\\)—enclosed by apostrophes.
- 2. One of the following escape sequences, enclosed by apostrophes:
- \n Newline
- \t Horizontal tab
- \v Vertical tab
- \b Backspace
- \r Carriage return
- \f Form feed
- \a Alert (a bell or beep sound)
- \\ Backslash
- \' Single quote (apostrophe)
- \" Double quote (quotation mark)
- \0 Null character (all 0 bits)
- \ddd Octal equivalent (one, two, or three octal digits specifying the integer value of the desired character)
- \xdd Hexadecimal equivalent (one or more hexadecimal digits specifying the integer value of the desired character)

Even though an escape sequence is written as two or more characters, each escape sequence represents a single character in the character set. The alert character (\a) is the same as what is called the BEL character in ASCII. On old mechanical printers, it actually rang a bell. These days, it causes the terminal program to make a beeping sound. You can output the alert character like this:

```cpp
cout << '\a';
```

In the list of escape sequences above, the entries labeled Octal equivalent and Hexadecimal equivalent let you refer to any character in your machine's character set by specifying its integer value in either octal (base-8) or hexadecimal (base-16). The reason for using these seemingly strange number bases is that, being powers of two, they translate more directly into binary.

Note that you can use an escape sequence within a string just as you can use any printable character within a string. The statement

```cpp
cout << "\aWhoops!\n";
```

beeps the beeper, displays Whoops!, and terminates the output line. The statement

```cpp
cout << "She said \"Hi!\"";
```

outputs

```
She said "Hi!"
```

and does not terminate the output line.

- Symbols
- -- (double minus). See decrement operators (--)
- # (pound sign), directive syntax, 70
- % (modulus) operator, 99-100
- & (ampersand), for declaring reference parameters, 364, 367, 368, 369, 370
- && (AND operator), 212-214
- /* */, comment syntax, 65
- :: (double colon), scope resolution operator, 414
- @entry, function documentation, 382
- _ (underscore), identifiers beginning with, 49
- { (left brace), C++ functions, 47
- { (braces), block syntax, 66-67, 202
- || (OR operator), 212-214
- } (right brace), C++ functions, 47
- -> (right arrow), header syntax, 71
- << (left arrows), bitwise operator, 329
- << (left arrows), insertion operator. See insertion operator (<<)
- >> (right arrows), bitwise operator, 319
- >> (right arrows), extraction operator. See extraction operator (>>)
- == (equals). See assignment operator (=)
- == (double equals). See relational operators (==)
- \ (backslash), printing string that includes double quote symbol, 63, 77
- ?: (conditional operator), 330, 333
- / (forward slash), division operator, 99-100
- ~ (minus) sign, in integral types, 94
- ! (NOT operator), 212-214, 260-261

- . (period), member selector, 605, 632
- ; (semicolon)
- blocks and, 204
- Do-While statement ending in, 316-317
- expression statements and, 321
- function prototype ending with, 395
- infinite loops and, 296-297
- for statements and, 321
- " (double quotes), printing string that includes double quote symbol, 63, 77
- () (parentheses)
- overriding order or evaluation in expression, 218
- testing and debugging hints, 237-238
- A
- abstract data types (ADTs)
- case study comparing two TimeOfDay objects, 635-657
- implementation file (Name ADT), 658-663
- implementation file (TimeOfDay ADT), 622-625
- implementation of, 620-621
- Name ADT, 658
- operation categories, 622
- overview of, 620
- specification of, 620
- abstract steps
- hierarchical solution tree, 169
- modules beginning life as, 170
- abstraction
- abstract data types, 620-622
- class design and, 647-648
- control abstraction, 451, 620
