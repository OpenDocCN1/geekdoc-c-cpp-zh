
notation. The value 123456789.5 may print on some systems as 1.23457e+08

You can use the manipulator named fixed to force all subsequent floating-point output to appear in decimal form rather than scientific notation: cout << fixed << 3.8 * x;

Second, if the number is a whole number, C++ doesn't print a decimal point. Thus the value 95.0 is output as

95

To force decimal points to be displayed in subsequent floating-point output, even for whole numbers, you can use the manipulator showpoint: cout << showpoint << floatVar;

Third, you often would like to control the number of decimal places (digits to the right of the decimal point) that are displayed. If your program is supposed to print the 5% sales tax on a certain amount, for example, the statement cout << "Tax is $" << price * 0.05;

may produce the following output:

Tax is $17.7435

Obviously, you would prefer to display the result to two decimal places. To do so, use the setprecision manipulator as follows: cout << fixed << setprecision(2) << "Tax is $" << price * 0.05;

Provided that fixed has already been specified, the argument to setprecision specifies the desired number of decimal places. Unlike setw, which applies only to the very next item printed, the value sent to setprecision remains in effect for all subsequent output (until you change it with another call to setprecision). Here are some examples in which setprecision is used in conjunction with setw, given that x is 310.0 and y is 4.827:

| Statement | Output |
| :--- | :--- |
| `cout << fixed;` | |
| `cout << setw(10)` | |
| `cout << setprecision(2) << x;` | `310.0` |
| `cout << setw(10)` | |
| `cout << setprecision(5) << x;` | `310.0000` |
| `cout << setw(7)` | |
| `cout << setprecision(5) << x;` | `310.00000 (expands to nine positions)` |
| `cout << setw(6)` | |
| `cout << setprecision(2) << y;` | `4.83 (last displayed digit is rounded off)` |
| `cout << setw(6)` | |
| `cout << setprecision(1) << y;` | `4.8 (last displayed digit is rounded off)` |

Again, the total number of print positions is expanded if the fieldwidth specified by setw is too narrow. However, the number of positions for fractional digits is controlled entirely by the argument to setprecision.

For a scientific application, it may be desirable to force output values to be in scientific notation, which is accomplished using the scientific manipulator. When the output stream is in scientific mode, setprecision determines the number of digits displayed after the decimal point. We should also note that if neither fixed nor scientific mode has been set, then setprecision determines the number of digits displayed preceding the exponent. Here are two examples:

| Statement | Output |
| :--- | :--- |
| `cout << setprecision(5) << 12345678.0;` | `1.2346e+07` |
| `cout << scientific << setprecision(5) << 12345678.0;` | `1.23457e+07` |

In the first case, scientific notation is output because the number is big enough to cause the output stream to automatically change to e notation. (If a smaller number is subsequently output, the stream switches back to normal formatting.) Because no manipulator for fixed or scientific formatting has previously been inserted into the stream, setprecision formats the number to have five digits preceding the e. In the second case, the scientific manipulator switches the stream into scientific mode. In this mode, setprecision formats the number with five digits between the decimal point and the e. Subsequent output will be in scientific notation until a fixed manipulator is used.

The following table summarizes the manipulators we have discussed in this section. Manipulators without arguments are available through the header file iostream. Those with arguments require the header file iomanip.

| Header File | Manipulator | Argument Type | Effect |
| :--- | :--- | :--- | :--- |
| <iostream> | endl | None | Terminates the current output line |
| <iostream> | showpoint | None | Forces display of a decimal point in floating-point output |
| <iostream> | fixed | None | Activates fixed-point notation in floating-point output |
| <iostream> | scientific | None | Activates scientific notation in floating-point output |
| <iomanip> | setw(n) | int | Sets the fieldwidth to n |
| <iomanip> | setprecision(n) | int | Sets the floating-point precision to n digits |

The following program and output demonstrates the use of these manipulators.

//*****************program demonstrates floating-point manipulators**************
// This program demonstrates floating-point manipulators.

#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    double num = 1000;
    cout << setw(3) << 1776 << ' ' << 44 << endl;
    cout << setw(4) << showpoint << num << ' ' << 44.55 << endl;
    cout << setprecision(5) << 1776.12 << ' ' << num << endl;
    cout << num;
    return 0;
}

Output:

```
1776 44
1000.00 44.5500
1776.1 1000.0
1000.0
```

## Program Formatting

![](img/bd41361c8cd4e736eeb035c1237fbe0f_187_0.png)

As far as the compiler is concerned, C++ statements are free format: They can appear anywhere on a line, more than one can appear on a single line, and one statement can span several lines. The compiler needs blanks (or comments or new lines) only to separate important symbols, and it needs semicolons only to terminate statements. Of course, these restrictions are the bare minimum. In fact, it is extremely important that your programs be readable, both for your sake and for the sake of anyone else who has to examine them.

When you write an outline for an English paper, you follow certain rules of indentation to make it readable. These same kinds of rules can make your programs easier to read. It is much easier to spot a mistake in a neatly formatted program than in a messy one. Thus you should keep your program neatly formatted while you are working on it. If you've gotten lazy and let your program become messy while you were making a series of changes, take the time to straighten it up. Often the source of an error becomes obvious during the process of formatting the code.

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
int main() { float grossFootage; // Total square footage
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

Now look at the same program with proper formatting:

```cpp
// HouseCost program
// This program computes the cost per square foot of
// living space for a house, given the dimensions of
// the house, the number of stories, the size of the
// nonliving space, and the total cost less land
//********************************************************************
#include <iostream>
#include <iomanip>   // for setw() and setprecision()

using namespace std;

const float WIDTH = 30.0;      // Width of the house
const float LENGTH = 40.0;     // Length of the house
const float STORIES = 2.5;     // Number of full stories
const float NON_LIVING_SPACE = 825.0;  // Garage, closets, etc.
const float PRICE = 150000.0;  // Selling price less land

int main()
{
   float grossFootage;         // Total square footage
   float livingFootage;        // Living area
   float costPerFoot;          // Cost/foot of living area

   cout << fixed << showpoint; // Set up floating-pt. output format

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

## QUICK CHECK

![](img/bd41361c8cd4e736eeb035c1237fbe0f_189_0.png)

3.7.1 Neatly formatting a program makes it easier to find errors. True or false? (pp. 117–118)
