
## Program 16-1

```
// This program illustrates exception handling.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
double divide(double, double);

int main()
{
   int num1, num2;
   double quotient;

   cout << "Enter two numbers: ";
   cin >> num1 >> num2;
   try
```

## Program 16-1 (continued)

```
17 {
18     quotient = divide(num1, num2);
19     cout << "The quotient is " << quotient << endl;
20 }
21 catch (string exceptionString)
22 {
23     cout << exceptionString;
24 }
25 cout << "End of the program.\n";
26 return 0;
27 }
28
29 double divide(double numerator, double denominator)
30 {
31     if (denominator == 0)
32         throw string("ERROR: Cannot divide by zero.\n");
33     else
34         return numerator / denominator;
35 }
```

## Program Output with Example Input Shown in Bold

Enter two numbers: **12 2**[Enter]
The quotient is 6
End of the program.

## Program Output with Example Input Shown in Bold

Enter two numbers: **12 0**[Enter]
ERROR: Cannot divide by zero.
End of the program.

As you can see from the second output screen, the exception caused the program to jump out of the divide function and into the catch block. After the catch block has finished, the program resumes with the first statement after the try/catch construct.

## What If an Exception Is Not Caught?

There are two possible ways for a thrown exception to go uncaught. The first possibility is for the program to contain no catch blocks with an exception parameter of the right data type. The second possibility is for the exception to be thrown from outside a try block. In either case, the exception will cause the entire program to abort execution.

## Object-Oriented Exception Handling with Classes

Now that you have an idea of how the exception mechanism in C++ works, we will examine an object-oriented approach to exception handling. Let's begin by looking at the IntRange class:

## Contents of IntRange.h

```
1 #ifndef INTRANGE_H
2 #define INTRANGE_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange
8 {
9 private:
10 int input; // For user input
11 int lower; // Lower limit of range
12 int upper; // Upper limit of range
13 public:
14 // Exception class
15 class OutOfRange
16 { }; // Empty class declaration
17 // Member functions
18 IntRange(int low, int high) // Constructor
19 {
20 lower = low;
21 upper = high;
22 }
23 int getInput()
24 {
25 cin >> input;
26 if (input < lower || input > upper)
27 throw OutOfRange();
28 return input;
29 }
30 };
31 #endif
```

IntRange is a simple class whose member function, getInput, lets the user enter an integer value. The value is compared against the member variables lower and upper (which are initialized by the class constructor). If the value entered is less than lower or greater than upper, an exception is thrown indicating the value is out of range. Otherwise, the value is returned from the function.

Instead of throwing a string or some value of a primitive type, this function throws an exception class. Notice the empty class declaration that appears in the public section:

```
class OutOfRange
{ }; // Empty class declaration
```

Notice that the class has no members. The only important part of this class is its name, which will be used by the exception-handling code. Look at the if statement in the getInput function:

```
if (input < lower || input > upper)
throw OutOfRange();
```

The throw statement's argument, OutOfRange(), causes an instance of the OutOfRange class to be created and thrown as an exception. All that remains is for a catch block to handle the exception. Here is an example:

```
catch (IntRange::OutOfRange)
{
    cout << "That value is out of range.\n";
}
```

All that must appear inside the catch block's parentheses is the name of the exception class. The exception class is empty, so there is no need to declare an actual parameter. All the catch block needs to know is the type of the exception.

Since the OutOfRange class is declared in the IntRange class, its name must be fully qualified with the scope resolution operator. Program 16-2 shows the class at work in a driver program.

## Program 16-2

```
// This program demonstrates the use of object-oriented
// exception handling.
#include <iostream>
#include "IntRange.h"
using namespace std;

int main()
{
    IntRange range(5, 10);
    int userValue;

    cout << "Enter a value in the range 5 - 10: ";
    try
    {
        userValue = range.getInput();
        cout << "You entered " << userValue << endl;
    }
    catch (IntRange::OutOfRange)
    {
        cout << "That value is out of range.\n";
    }
    cout << "End of the program.\n";
    return 0;
}
```

## Program Output with Example Input Shown in Bold

Enter a value in the range 5 - 10: 12[Enter]
That value is out of range.
End of the program.

## Multiple Exceptions

The programs we have studied so far test only for a single type of error and throw only a single type of exception. In many cases, a program will need to test for several different types of errors and signal which one has occurred. C++ allows you to throw and catch multiple exceptions. The only requirement is that each different exception be of a different type. You then code a separate catch block for each type of exception that may be thrown in the try block.

For example, suppose we wish to expand the IntRange class so that it throws one type of exception if the user enters a value that is too low, and another type if the user enters a value that is too high. First, we declare two different exception classes, such as

```
// Exception classes
class TooLow
{ };
class TooHigh
{ };
```

An instance of the TooLow class will be thrown when the user enters a low value, and an instance of the TooHigh class will be thrown when a high value is entered.

Next we modify the getInput member function to perform the two error tests and throw the appropriate exception:

```
if (input < lower)
throw TooLow();
else if (input > upper)
throw TooHigh();
```

The entire modified class, which is named IntRange2, is shown here:

## Contents of IntRange2.h

```
1 #ifndef INTRANGE2_H
2 #define INTRANGE2_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange2
8 {
9 private:
10 int input; // For user input
11 int lower; // Lower limit of range
12 int upper; // Upper limit of range
13 public:
14 // Exception classes
15 class TooLow
16 { };
17 class TooHigh
18 { };
19 // Member functions
20 IntRange2(int low, int high) // Constructor
21 {
22 lower = low;
23 upper = high;
24 }
25 int getInput()
```
