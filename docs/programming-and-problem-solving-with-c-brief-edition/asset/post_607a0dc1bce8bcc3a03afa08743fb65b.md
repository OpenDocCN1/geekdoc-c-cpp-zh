

Provided that fixed has already been specified, the argument to setprecision specifies the desired number of decimal places. Unlike setw, which applies only to the very next item printed, the value sent to setprecision remains in effect for all subsequent output (until you change it with another call to setprecision). Here are some examples in which setprecision is used in conjunction with setw, given that x is 310.0 and y is 4.827:

| Statement | Output |
| :--- | :--- |
| `cout << fixed;` | |
| `<< setw(10);` | |
| `<< setprecision(2) << x;` | `310.0` |
| `cout << setw(10);` | |
| `<< setprecision(5) << x;` | `310.0000` |
| `cout << setw(7);` | |
| `<< setprecision(5) << x;` | `310.00000 (expands to nine positions)` |
| `cout << setw(6);` | |
| `<< setprecision(2) << y;` | `4.83 (last displayed digit is rounded off)` |
| `cout << setw(6);` | |
| `<< setprecision(1) << y;` | `4.8 (last displayed digit is rounded off)` |

Again, the total number of print positions is expanded if the fieldwidth specified by setw is too narrow. However, the number of positions for fractional digits is controlled entirely by the argument to setprecision.

For a scientific application, it may be desirable to force output values to be in scientific notation, which is accomplished using the scientific manipulator. When the output stream is in scientific mode, setprecision determines the number of digits displayed after the decimal point. We should also note that if neither fixed nor scientific mode has been set, then setprecision determines the number of digits displayed preceding the exponent. Here are two examples:

| Statement | Output |
| :--- | :--- |
| `cout << setprecision(5) << 12345678.0;` | `1.2346e+07` |
| `<< scientific` | |
| `<< setprecision(5) << 12345678.0;` | `1.23457e+07` |

In the first case, scientific notation is output because the number is big enough to cause the output stream to automatically change to e notation. (If a smaller number is subsequently output, the stream switches back to normal formatting.) Because no manipulator for fixed or scientific formatting has previously been inserted into the stream, setprecision formats the number to have five digits preceding the e. In the second case, the scientific manipulator switches the stream into scientific mode. In this mode, setprecision formats the number with five digits between the decimal point and the e. Subsequent output will be in scientific notation until a fixed manipulator is used.

The following table summarizes the manipulators we have discussed in this section. Manipulators without arguments are available through the header file iostream. Those with arguments require the header file iomanip.

| Header File | Manipulator | Argument Type | Effect |
| :--- | :--- | :--- | :--- |
| `<iostream>` | `endl` | None | Terminates the current output line |
| `<iostream>` | `showpoint` | None | Forces display of a decimal point in floating-point output |
| `<iostream>` | `fixed` | None | Activates fixed-point notation in floating-point output |
| `<iostream>` | `scientific` | None | Activates scientific notation in floating-point output |
| `<iomanip>` | `setw(n)` | int | Sets the fieldwidth to n |
| `<iomanip>` | `setprecision(n)` | int | Sets the floating-point precision to n digits |

The following program and output demonstrates the use of these manipulators.

```
//********************************************************************
// This program demonstrates floating-point manipulators.
//********************************************************************

#include <iostream>
#include <iomanip>

using namespace std;

int main()
{
   double num = 1000;

   cout << setw(3) << 1776 << ' ' << 44 << endl;
   cout << setw(4) << showpoint << num << ' ' << 44.55 << endl;
   cout << setprecision(5) << 1776.12 << ' ' << num << endl;

   return 0;
}
```

Output:

```
1776 44
1000.00 44.5500
1776.1 1000.0
```

## MATTERS OF STYLE Program Formatting

As far as the compiler is concerned, C++ statements are free format: They can appear anywhere on a line, more than one can appear on a single line, and one statement can span several lines. The compiler needs blanks (or comments or new lines) only to separate important symbols, and it needs semicolons only to terminate statements. Of course, these conventions are the bare minimum. In fact, it is extremely important that your programs be readable, both for your sake and for the sake of anyone else who has to examine them.

When you write an outline for an English paper, you follow certain rules of indentation to make it readable. These same kinds of rules can make your programs easier to read. It is much easier to spot a mistake in a neatly formatted program than in a messy one. Thus you should keep your program neatly formatted while you are working on it. If you’ve gotten lazy and let your program become messy while you were making a series of changes, take the time to straighten it up. Often the source of an error becomes obvious during the process of formatting the code.

Take a look at the following program for computing the cost per square foot of a house. Although it compiles and runs correctly, it does not conform to any formatting standards.

```
// HouseCost program
// This program computes the cost per square foot of
// living space for a house, given the dimensions of

// the house, the number of stories, the size of the
// nonliving space, and the total cost less land
#include <iostream>
#include <iomanip> // For setw() and setprecision()
using namespace std;
const float WIDTH = 30.0; // Width of the house
const float LENGTH = 40.0; // Length of the house
const float STORIES = 2.5; // Number of full stories
const float NON_LIVING_SPACE = 825.0; // Garage, closets, etc.
const float PRICE = 150000.0; // Selling price less land
int main() // float getFootage(); // Total square footage
float livingFootage; // Living area
float costPerFoot; // Cost/foot of living area
cout << fixed << showpoint; // Set up floating-pt.
// output format

grossFootage = LENGTH * WIDTH * STORIES; livingFootage =
grossFootage - NON_LIVING_SPACE; costPerFoot = PRICE /
livingFootage; cout << "Cost per square foot is "
<< setw(6) << setprecision(2) << costPerFoot << endl;
return 0; }
```

## MATTERS OF STYLE Program Formatting, continued

Now look at the same program with proper formatting:

```cpp
// HouseCost program
// This program computes the cost per square foot of
// a house. For a house, given the dimensions of
// the living space, number of stories, the size of the
// nonliving space, and the total cost less land
#include <iostream>
#include <iomanip>      // For setw() and setprecision()
using namespace std;
const float WIDTH = 30.0;       // Width of the house
const float LENGTH = 40.0;      // Length of the house
const float STORIES = 2.5;      // Number of full stories
const float NON_LIVING_SPACE = 825.0; // Garage, closets, etc.
const float PRICE = 150000.0;   // Selling price less land
int main()
{
   float grossFootage;      // Total square footage
   float livingFootage;     // Living area
   float costPerFoot;       // Cost/foot of living area
   cout << fixed << showpoint;   // Set up floating-pt. output format
   grossFootage = LENGTH * WIDTH * STORIES;
   livingFootage = grossFootage - NON_LIVING_SPACE;
   costPerFoot = PRICE / livingFootage;
   cout << "Cost per square foot is "
        << setw(6) << setprecision(2) << costPerFoot << endl;
   return 0;
}
```

Need we say more?

Appendix F talks about programming style. Use it as a guide when you are writing programs.

- **3.7.1** Neatly formatting a program makes it easier to find errors. True or false? (pp. 120–121)
- **3.7.2** Which stream manipulator would you use to set the output precision for floating-point values? (pp. 117–118)

- 3.7.3 What library must be included to set the output precision for floating-point values? (p. 119)
- 3.7.4 What does the setw manipulator do for us? (p. 115)
- 3.7.5 What does the showpoint manipulator do? (p. 117)
- 3.7.6 What manipulator is used to output scientific notation? (p. 118)

## 3.8 Additional string Operations

Now that we have introduced numeric types and function calls, we can take advantage of additional features of the string data type. In this section, we introduce four functions that operate on strings: length, size, find, and substr.

### The length and size Functions

The length function, when applied to a string variable, returns an unsigned integer value that equals the number of characters currently in the string. If myName is a string variable, a call to the length function looks like this:

```
myName.length()
```

You specify the name of a string variable (here, myName), then a dot (period), and then the function name and argument list. The length function requires no arguments to be passed to it, but you still must use parentheses to signify an empty argument list. Also, length is a value-returning function, so the function call must appear within an expression:

```
string firstName;
string fullName;
firstName = "Alexandra";
cout << firstName.length() << endl; // Prints 9
fullName = firstName + " Jones";
cout << fullName.length() << endl; // Prints 15
```

Perhaps you are wondering about the syntax in a function call like

```
firstName.length()
```

This expression uses a C++ notation called dot notation. There is a dot (period) between the variable name firstName and the function name length. Certain programmer-defined data types, such as string, have functions that are tightly associated with them, and dot notation is required in the function calls. Suppose you forget to use dot notation, writing the function call as

```
length()
```

You will get a compile-time error message, something like UNDECLARED IDENTIFIER. The compiler thinks you are trying to call an ordinary function named length, not the length function associated with the string type. In Chapter 4, we discuss the meaning behind dot notation.

Some people refer to the length of a string as its size. To accommodate both terms, the string type provides a function named size. Both firstName.size() and firstName.length() return the same value.

