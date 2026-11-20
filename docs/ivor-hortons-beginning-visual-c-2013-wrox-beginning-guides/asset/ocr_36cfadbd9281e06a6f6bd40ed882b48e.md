| ESCAPE SEQUENCE | WHAT IT DOES | ESCAPE SEQUENCE | WHAT IT DOES |
|---|---|---|---|
| \\a | Sounds a beep | \\b | Backspace |
| \\n | Newline | \\t | Tab |
| \\' | Single quote | \\" | Double quote |
| \\\\ | Backslash | \\? | Question mark |

Obviously, if you want to be able to include a backslash or a double quote as a character in a string, you must use the appropriate escape sequences to represent them. Otherwise, the backslash would be interpreted as the start of another escape sequence, and the double quote would indicate the end of the character string. Similarly, to define a single quote character literal you must use '\''.

Of course, you can use escape sequences in the initialization of variables of type char. For example:

```
char Tab {'\\t'}; // Initialize with tab character
```

> **NOTE** You can put a question mark in a string or a character literal. The \\? escape sequence is there to avoid conflicts with trigraphs, which are a C language construct consisting of three characters that begin with ??. Trigraphs are for defining characters in environments that have a limited character set where the characters otherwise could not be specified. Trigraphs are rarely used today, but they are still part of the language standard.

# TRY IT OUT Using Escape Sequences

Here's a program that uses some of the escape sequences from the table in the previous section:

```
// Ex2_04.cpp
// Using escape sequences
#include <iostream>
using std::cout;
int main()
{
   char newline {'\\n'}; // Newline escape sequence
   cout << newline;
   cout << "\\"We'll make our escapes in sequence*", he said.";
   cout << "\\n\\tThe program's over, it\\'s time to make a beep beep.\\a\\a";
   cout << << newline; // Start on a new line
   return 0; // Exit program
}
```

If you compile and execute this example, it will produce the following output:

```
*We'll make our escapes in sequence*, he said.
The program's over, it's time to make a beep beep.
```