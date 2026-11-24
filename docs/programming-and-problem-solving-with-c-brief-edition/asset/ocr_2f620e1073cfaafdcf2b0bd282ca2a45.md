Here's an example of a program with just one function, the main function:

```
// PrintName program
// This program prints a name in two different formats
//**************************************************
#include <iostream>        // For cout, endl
#include <string>
using namespace std;

const string FIRST = "Herman";  // Person's first name
const string LAST = "Smith";    // Person's last name
const char MIDDLE = 'G';        // Person's middle initial

int main()
{
   string firstLast;   // Name in first-last format
   string lastFirst;   // Name in last-first format

   firstLast = FIRST + " " + LAST;
   cout << "Name in first-last format is " << firstLast << endl;

   lastFirst = LAST + ", " + FIRST + ", ";
   cout << "Name in last-first-initial format is ";
   cout << lastFirst << MIDDLE << '.' << endl;

   return 0;
}
```

The program begins with a comment that explains what the program does. Immediately after the comment, the following lines appear:

```
#include <iostream>
#include <string>
using namespace std;
```

The #include lines instruct the C++ system to insert into our program the contents of the files named iostream and string. The first file contains information that C++ needs to output values to a stream such as cout. The second file contains information about the programmer-defined data type string. We discuss the purpose of these #include lines and the using statement a little later in the chapter.

Next comes a declaration section in which we define the constants FIRST, LAST, and MIDDLE. Comments explain how each identifier is used. The rest of the program is the function definition for our main function. The first line is the function heading: the reserved word int, the name of the function, and then opening and closing parentheses. (The parentheses inform the compiler that main is the name of a function, and not a variable or named