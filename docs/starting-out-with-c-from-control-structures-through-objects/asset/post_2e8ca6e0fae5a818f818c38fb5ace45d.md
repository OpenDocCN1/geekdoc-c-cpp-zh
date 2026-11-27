
## Handling an Exception

To try to catch an exception, a program must have a try/catch construct. The general format of the try/catch construct is:

```
try
{
   // code here calls functions or object member
   // functions that might throw an exception.
}
catch (ExceptionParameter)
{
   // code here handles the exception
}
// Repeat as many catch blocks as needed.
```

The first part of the construct is the try block. This starts with the key word try and is followed by a block of code executing any statements that might directly or indirectly cause an exception to be thrown. The try block is immediately followed by one or more catch blocks, which are the exception handlers. A catch block starts with the key word catch, followed by a set of parentheses containing the definition of an exception parameter. For example, here is a try/catch construct that can be used with the divide function:

```
try
{
   quotient = divide(num1, num2);
   cout << "The quotient is " << quotient << endl;
}
catch (string exceptionString)
{
   cout << exceptionString;
}
```

Because the divide function throws an exception whose value is a string, there must be an exception handler that catches a string. The catch block shown catches the error message in the exceptionString parameter, and then displays it with cout. Now let's look at an entire program to see how throw, try, and catch work together. In the first sample run of Program 16-1, valid data are given. This shows how the program should run with no errors. In the second sample running, a denominator of 0 is given. This shows the result of the exception being thrown.

## Program 16-1 (continued)

```
1 // This program demonstrates an exception being thrown and caught.
2 #include <iostream>
3 #include <string>
4 using namespace std;
5
6 // Function prototype
7 double divide(int, int);
8
9 int main()
10 {
11     int num1, num2; // To hold two numbers
12     double quotient; // To hold the quotient of the numbers
13
14     // Get two numbers.
15     cout << "Enter two numbers: ";
16     cin >> num1 >> num2;
17
18     // Divide num1 by num2 and catch any
19     // potential exceptions.
20     try
21     {
22         quotient = divide(num1, num2);
23         cout << "The quotient is " << quotient << endl;
24     }
25     catch (string exceptionString)
26     {
27         cout << exceptionString;
28     }
29
30     cout << "End of the program.\n";
31     return 0;
32 }
33
34 //****************************************************************
35 // The divide function divides the numerator *
36 // by the denominator. If the denominator is *
37 // zero, the function throws an exception. *
38 //****************************************************************
39
40 double divide(int numerator, int denominator)
41 {
42     if (denominator == 0)
43     {
44         string exceptionString = "ERROR: Cannot divide by zero.\n";
45         throw exceptionString;
46     }
47
48     return static_cast<double>(numerator) / denominator;
49 }
```

## Program Output with Example Input Shown in Bold

Enter two numbers: **12 2 [Enter]**
The quotient is 6
End of the program.

## Program Output with Different Example Input Shown in Bold

Enter two numbers: **12 0 [Enter]**
ERROR: Cannot divide by zero.
End of the program.

As you can see from the second output screen, the exception caused the program to jump out of the divide function and into the catch block. After the catch block has finished, the program resumes with the first statement after the try/catch construct. This is illustrated in Figure 16-1.

## Figure 16-1

![](img/cb50af9c16179642c9b2f83307a76847_978_0.png)

In the first output screen the user entered nonnegative values. No exception was thrown in the try block, so the program skipped the catch block and jumped to the statement immediately following the try/catch construct, which is in line 30. This is illustrated in Figure 16-2.

## Figure 16-2

![](img/cb50af9c16179642c9b2f83307a76847_978_1.png)

## What if an Exception Is Not Caught?

There are two possible ways for a thrown exception to go uncaught. The first possibility is for the try/catch construct to contain no catch blocks with an exception parameter of the right data type. The second possibility is for the exception to be thrown from outside a try block. In either case, the exception will cause the entire program to abort execution.

## Object-Oriented Exception Handling with Classes

Now that you have an idea of how the exception mechanism in C++ works, we will examine an object-oriented approach to exception handling. Recall the Rectangle class that was introduced in Chapter 13. That class had the mutator functions setWidth and setLength for setting the rectangle's width and length. If a negative value was passed to either of these functions, the class displayed an error message and aborted the program. The following code shows an improved version of the Rectangle class. This version throws an exception when a negative value is passed to setWidth or setLength. (These files are stored in the Student Source Code Folder Chapter 16\Rectangle Version 1.)

## Contents of Rectangle.h (Version 1)

```
// Specification file for the Rectangle class
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
   private:
      double width;   // The rectangle's width
      double length;  // The rectangle's length
   public:
   // Exception class
   class NegativeSize
   { };              // Empty class declaration

   // Default constructor
   Rectangle()
   { width = 0.0; length = 0.0; }

   // Mutator functions, defined in Rectangle.cpp
   void setWidth(double);
   void setLength(double);

   // Accessor functions
   double getWidth() const
   { return width; }

   double getLength() const
   { return length; }

   double getArea() const
   { return width * length; }
};
#endif
```

Notice the empty class declaration that appears in the public section, in lines 12 and 13. The NegativeSize class has no members. The only important part of the class is its name, which will be used in the exception-handling code. Now look at the Rectangle.cpp file, where the setWidth and setLength member functions are defined.

## Contents of Rectangle.cpp (Version 1)

```
1 // Implementation file for the Rectangle class.
2 #include "Rectangle.h"
3
4 //********************************************************
5 // setWidth sets the value of the member variable width. *
6 //********************************************************
7
8 void Rectangle::setWidth(double w)
9 {
10     if (w >= 0)
11         width = w;
12     else
13         throw NegativeSize();
14 }
15
16 //**************************************************************
17 // setLength sets the value of the member variable length. *
18 //**************************************************************
19
20 void Rectangle::setLength(double len)
21 {
22     if (len >= 0)
23         length = len;
24     else
25         throw NegativeSize();
26 }
```

In the setWidth function, the parameter w is tested by the if statement in line 10. If w is greater than or equal to 0, its value is assigned to the width member variable. If w holds a negative number, however, the statement in line 13 is executed:

```
throw NegativeSize();
```

The throw statement's argument, NegativeSize(), causes an instance of the NegativeSize class to be created and thrown as an exception.

The same series of events takes place in the setLength function. If the value in the len parameter is greater than or equal to 0, its value is assigned to the length member variable. If len holds a negative number, an instance of the NegativeSize class is thrown as an exception in line 25.

This way of reporting errors is much more graceful than simply aborting the program. Any code that uses the Rectangle class must simply have a catch block to handle the NegativeSize exceptions that the Rectangle class might throw. Program 16-2 shows an example. (This file is stored in the Student Source Code Folder Chapter 16\Rectangle Version 1.)

## Program 16-2

```
1 // This program demonstrates Rectangle class exceptions.
2 #include <iostream>
3 #include "Rectangle.h"
4 using namespace std;
5
6 int main()
7 {
8     double width;
9     double length;
10
11     // Create a Rectangle object.
12     Rectangle myRectangle;
13
```
