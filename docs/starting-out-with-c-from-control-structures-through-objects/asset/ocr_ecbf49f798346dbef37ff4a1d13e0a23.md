The try block, in lines 21 through 27, contains code that can throw two different types of exceptions. The statement in line 23 can potentially throw a NegativeWidth exception, and the statement in line 24 can potentially throw a NegativeLength exception. To handle each of these types of exception, there are two catch statements. The statement in line 28 catches NegativeWidth exceptions, and the statement in line 33 catches NegativeLength exceptions.

When an exception is thrown by code in the try block, C++ searches the try/catch construct for a catch statement that can handle the exception. If the construct contains a catch statement that is compatible with the exception, control of the program is passed to the catch block.

# Using Exception Handlers to Recover from Errors

Program 16-3 demonstrates how a try/catch construct can have several catch statements in order to handle different types of exceptions. However, the program does not use the exception handlers to recover from any of the errors. When the user enters a negative value for either the width or the length, this program still halts. Program 16-4 shows a better example of effective exception handling. It attempts to recover from the exceptions and get valid data from the user. (This file is stored in the Student Source Code Folder Chapter 16\Rectangle Version 2.).

```
Program 16-4

// This program handles the Rectangle class exceptions.
#include <iostream>
#include "Rectangle.h"
using namespace std;

int main()
{
   double width;       // Rectangle's width
   double length;      // Rectangle's length
   bool tryAgain = true; // Flag to redo input
   // Create a Rectangle object.
   Rectangle myRectangle;
   // Get the Rectangle's width.
   cout << "Enter the rectangle's width: ";
   cin >> width;
   // Store the width in the myRectangle object.
   myRectangle.setWidth(width);
   while (tryAgain)
   {
      try
      {
         myRectangle.setWidth(width);
         // If no exception was thrown, then the
         // next statement will execute.
         tryAgain = false;
      }
   }
}
```