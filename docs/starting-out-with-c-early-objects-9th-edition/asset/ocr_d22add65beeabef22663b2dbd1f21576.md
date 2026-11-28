# # Using Constructors to Open Files

Using one of the initialization constructors, you can create a stream object and open a file in a single statement:

```
fstream outFile("inout.txt", ios::in | ios::out);
```

# # Output Formatting and I/O Manipulators

The I/O manipulators you learned about in Chapter 3 can be used on stream objects. In particular, the manipulators

+   - setw(n)
+   - showpoint
+   - left
+   - fixed
+   - setprecision(n)
+   - right

can be used on fstream, ofstream, and ostrstream objects. To illustrate, consider the need for a function that takes an argument of type double representing the price of an item in dollars and returns a string that starts with the dollar sign $ and represents the value of the price to two decimal places. For example, an amount of 12.5 passed as parameter would result in the function returning the string $12.50. We can easily write this function using our knowledge of ostrstream gained from Chapter 12:

```
string dollarFormat(double amount)
{
   // Create ostrstream object
   ostrstream outStr;

   // Set up format information and write to outStr.
   outStr << showpoint << fixed << setprecision(2);
   outStr << '$' << amount;

   // Extract and return the string inside outStr.
   return outStr.str();
}
```

Program 13-2 uses the dollarFormat function to write a neatly formatted table of prices. The prices are given in a two-dimensional array. The program formats each price and prints a table of all prices, with each price being right-justified in a column of width 10.

# # Program 13-2

```
1 // This program demonstrates the use of an ostrstream
2 // object to do sophisticated formatting.
3 #include <iostream>
4 #include <iomanip>
5 #include <sstream>
6 using namespace std;
7
8 string dollarFormat(double); // Function Prototype
9
```