
6.23 The following program asks the user to enter two numbers. What is the output of the program if the user enters 12 and 14?

```cpp
#include <iostream>
using namespace std;

void func1(int &, int &);
void func2(int &, int &, int &);
void func3(int, int, int);

int main()
{
   int x = 0, y = 0, z = 0;
   cout << x << " " << y << " " << z << endl;
   func1(x, y);
   cout << x << " " << y << " " << z << endl;
   func2(x, y, z);
   cout << x << " " << y << " " << z << endl;
   func3(x, y, z);
   cout << x << " " << y << " " << z << endl;
   return 0;
}

void func1(int &a, int &b)
{
   cout << "Enter two numbers: ";
   cin >> a >> b;
}

void func2(int &a, int &b, int &c)
{
   b++;
   c--;
   a = b + c;
}

void func3(int a, int b, int c)
{
   a = b - c;
}
```

## 6.14 Overloading Functions

**CONCEPT:** Two or more functions may have the same name, as long as their parameter lists are different.

Sometimes you will create two or more functions that perform the same operation, but use a different set of parameters, or parameters of different data types. For instance, in Program 6-12 there is a square function that uses a double parameter. But suppose you also wanted a square function that works exclusively with integers and accepts an int as its argument. Both functions would do the same thing, return the square of their argument. The only difference is the data type involved in the operation. If you were to use both these functions in the same program, you could assign a unique name to each function. For example, the function that squares an int might be named squareInt, and the one that squares a double might be named squareDouble. C++, however, allows you to overload function names. That means you may assign the same name to multiple functions, as long as their parameter lists are different. Program 6-27 uses two overloaded square functions.

### Program 6-27

```cpp
// This program uses overloaded functions.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
int square(int);
double square(double);

int main()
{
   int userInt;
   double userReal;

   // Get an int and a double
   cout << "Enter an integer and a floating-point value: ";
   cin >> userInt >> userReal;

   // Display their squares:
   cout << "Here are their squares: ";
   cout << fixed << showpoint << setprecision(2);
   cout << square(userInt) << " " << square(userReal) << endl;
   return 0;
}

/********************************************************
*     overloaded function square                         *
*     This function returns the square of the value      *
*     passed into its int parameter.                     *
********************************************************/
int square(int number)
{
   return number * number;
}

/********************************************************
*     overloaded function square                         *
*     This function returns the square of the value      *
*     passed into its double parameter.                  *
********************************************************/
double square(double number)
{
   return number * number;
}
```

**Program Output with Example Input Shown in Bold**
Enter an integer and a floating-point value: 12 4.2[Enter]
Here are their squares: 144 and 17.64

Here are the headers for the square functions used in Program 6-27:

```cpp
int square(int number)
double square(double number)
```

In C++, each function has a signature. The function signature is the name of the function and the data types of the function's parameters in the proper order. The square functions in Program 6-27 would have the following signatures:

```cpp
square(int)
square(double)
```

When an overloaded function is called, C++ uses the function signature to distinguish it from other functions with the same name. In Program 6-27, when an int argument is passed to square, the version of the function that has an int parameter is called. Likewise, when a double argument is passed to square, the version with a double parameter is called.

Note that the function's return value is not part of the signature. The following functions could not be used in the same program because their parameter lists aren't different.

```cpp
int square(int number)
{
    return number * number;
}
double square(int number) // Wrong! Parameter lists must differ
{
    return number * number;
}
```

Overloading is also convenient when there are similar functions that use a different number of parameters. For example, consider a program with functions that return the sum of integers. One returns the sum of two integers, another returns the sum of three integers, and yet another returns the sum of four integers. Here are their function headers:

```cpp
int sum(int num1, int num2)
int sum(int num1, int num2, int num3)
int sum(int num1, int num2, int num3, int num4)
```

Because the number of parameters is different in each, they may all be used in the same program. Program 6-28 uses two functions, each named calcWeeklyPay, to determine an employee's gross weekly pay. One version of the function uses an int and a double parameter, while the other version only uses a double parameter.

### Program 6-28

```cpp
// This program demonstrates overloaded functions to calculate
// the gross weekly pay of hourly-wage or salaried employees.

#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
char getChoice();
double calcWeeklyPay(int, double);
double calcWeeklyPay(double);

int main()
{
   char selection; // Menu selection
   int worked; // Weekly hours worked
   double rate, // Hourly pay rate
          yearly; // Annual salary

   // Set numeric output formatting
   cout << fixed << showpoint << setprecision(2);

   // Display the menu and get a selection
   cout << "Do you want to calculate the weekly pay of\n";
   cout << " (H) an hourly-wage employee, or \n";
   cout << " (S) a salaried employee? ";
   cout << "\n";
   selection = getChoice();

   // Process the menu selection
   switch (selection)
   { // Hourly employee
   case 'H' :
   case 'h' : cout << "How many hours were worked? ";
      cin >> worked;
      cout << "What is the hourly pay rate? ";
      cin >> rate;
      cout << "The gross weekly pay is $";
      cout << calcWeeklyPay(worked, rate) << endl;
      break;

   // Salaried employee
   case 'S' :
   case 's' : cout << "What is the annual salary? ";
      cin >> yearly;
      cout << "The gross weekly pay is $";
      cout << calcWeeklyPay(yearly) << endl;
   }
   return 0;
}

/************************************************************
* getChoice
* Accepts and returns user's validated menu choice. *
************************************************************/
char getChoice()
{
   char letter; // Holds user's letter choice

   // Get the user's choice
   cin >> letter;

   // Validate the choice
   while (letter != 'H' && letter != 'h'
      && letter != 'S' && letter != 's')
   {
      cout << "Enter H or S: ";
      cin >> letter;
   }
   // Return the choice
   return letter;
}

/********************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of an hourly-wage employee. Parameters hours and payRate *
* hold the number of hours worked and the hourly pay rate. *
********************************************************************/
double calcWeeklyPay(int hours, double payRate)
{
   return hours * payRate;
}

/********************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of a salaried employee. The parameter annSalary holds the *
* employee's annual salary. *
********************************************************************/
double calcWeeklyPay(double annSalary)
{
   return annSalary / 52.0;
}
```

**Program Output with Example Input Shown in Bold**

Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? H[Enter]
How many hours were worked? 40[Enter]
What is the hourly pay rate? 18.50[Enter]
The gross weekly pay is $740.00

**Program Output with Other Example Data Shown in Bold**

Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? S[Enter]
What is the annual salary? 48000.00[Enter]
The gross weekly pay is $923.08
