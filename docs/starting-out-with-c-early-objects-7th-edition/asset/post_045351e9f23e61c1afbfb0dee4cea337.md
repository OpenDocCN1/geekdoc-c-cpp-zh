
multiple functions, as long as their parameter lists are different. Program 6-27 uses two overloaded square functions.

## Program 6-27

```cpp
// This program uses overloaded functions.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
double square(int);
double square(double);

int main()
{
   int userInt;
   double userDouble;

   // Get an int and a double
   cout << "Enter an integer and a floating-point value: ";
   cin >> userInt >> userDouble;

   // Display their squares.
   cout << "Here are their squares: ";
   cout << square(userInt) << " " << square(userDouble) << endl;
   return 0;
}

//**********************************************************
// This function returns the square of the value *
// passed into its int parameter. *
//**********************************************************
int square(int number)
{
   return number * number;
}

// overloaded function square
// this function returns the square of the value
// passed into its double parameter.
double square(double number)
{
   return number * number;
}
```

> Program Output with Example Input Shown in Bold
> Enter an integer and a floating-point value: 12 4.2(Enter)
> Here are their squares: 144 and 17.64

Here are the headers for the square functions
used in Program 6-27:

```
int square(int);
double square(double);
```

In C++, each function has a signature. The
function signature is the name of the function and
the data types of the function's parameters in the
proper order. The square functions in Program 6-
27 would have the following signatures:

```
square(int)
square(double)
```

When an overloaded function is called, C++ uses
the function signature to distinguish it from other
functions with the same name. In Program 6-27,
when an argument is passed to square, the
version of the function that has an int parameter
is called. Likewise, when a double argument is
passed to square, the version with a double
parameter is called.

Note that the function's return value is not part of
the signature. The following functions could not
be used in the same program because their

parameter lists aren't different.

```cpp
int square(int number)
{
    return number * number;
}
double average(int number) // Wrong! Parameter lists
must differ
{
    return number * number;
}
```

Overloading is also convenient when there are similar functions that use a different number of parameters. For example, consider a program with functions that return the sum of integers. One function might accept two integers, another might accept the sum of three integers, and yet another returns the sum of four integers. Here are their function headers:

```
int sum(int num1, int num2)
int sum(int num1, int num2, int num3)
int sum(int num1, int num2, int num3, int num4)
```

Because the number of parameters is different in each, they may all be used in the same program. Program 6-28 uses two functions, each named calculateWeeklyPay, to determine an employee's gross weekly pay. One version of the function uses an int and a double parameter, while the other version only uses a double parameter.

## Program 6-28

```cpp
// This program demonstrates overloaded functions to calculate
// the gross weekly pay of hourly-wage or salaried employees.
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
double calcWeeklyPay(int, double);
double calcWeeklyPay(double);

int main()
{
   int choice; // Menu selection
   int hours; // Weekly hours worked
   double rate; // Hourly pay rate
   double salary; // Annual salary

   // Set numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Display the menu and get a selection.
   cout << "Do you want to calculate the weekly pay of an\n";
   cout << "(H)ourly-wage employee, or an \n";
   cout << "(S)alaried employee?\n";
   cin >> choice;

   // Process the menu selection
   switch (choice)
   {
   case 'H': // Hourly employee
   case 'h':
      cout << "How many hours were worked? ";
      cin >> hours;
      cout << "What is the hourly pay rate? ";
      cin >> rate;
      cout << "The gross weekly pay is $";
      cout << calcWeeklyPay(hours, rate) << endl;
      break;
   case 'S':
      cout << "What is the annual salary? ";
      cin >> salary;
      cout << "The gross weekly pay is $";
      cout << calcWeeklyPay(salary) << endl;
   }
   return 0;
}

//********************************************************
// getChoice
// Accepts and returns user's validated menu choice. *
//********************************************************
char getChoice()
{
   char letter; // Holds user's letter choice
   // Get the user's choice
   cin >> letter;
   // Validate the user's choice
   while (toupper(letter) != 'H'
   && letter != 'B' && letter != 'S'
   && letter != 'I')
   {
   cout << "Enter H or S: ";
   cin >> letter;
   }
   //
   // Return the choice
   return letter;
}
```

```cpp
/************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of an hourly-wage employee. Parameters: hours and payRate. *
************************************************************/
double calcWeeklyPay(int hours, double payRate)
{
   return hours * payRate;
}


/************************************************************
* overloaded function calcWeeklyPay *
* This function calculates and returns the gross weekly pay *
* of a salaried employee. The parameter annualSalary *
* holds the employee's annual salary. *
************************************************************/
double calcWeeklyPay(double annualSalary)
{
   return annualSalary / 52.0;
}
```

**Program Output with Example Input Shown in Bold**
Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? **H[Enter]**
How many hours were worked? **40[Enter]**
What is the hourly pay rate? **15.50[Enter]**
The gross weekly pay is $740.00

**Program Output with Other Example Data Shown in Bold**
Do you want to calculate the weekly pay of
(H) an hourly-wage employee, or
(S) a salaried employee? **S[Enter]**
What is the annual salary? **48000.00[Enter]**
The gross weekly pay is $923.08

## 6.15 The exit() Function

CONCEPT: The exit() function causes a program to terminate, regardless of which function or control mechanism is executing.

A C++ program stops working when a return statement in function main is encountered. When

other functions end, however, the program does not stop. Control of the program goes back to the place immediately following the function call. Sometimes, however, the programmer wishes, under certain conditions, to terminate a program in a function other than `main`. To accomplish this, the `exit` function is used.

When the `exit` function is called, it causes the program to stop, regardless of which function contains the call. Program 6-29 demonstrates this.

## Program 6-29

```cpp
// This program shows how the exit function causes a program
// to stop executing.
#include <iostream>
#include <cstdlib> // Needed for the exit function
using namespace std;

// Function prototype
void someFunction();

int main()
{
   cout << "Starting program...\n";
   someFunction();
   cout << "Ending program...\n";
   return 0;
}

//**************************************************************
// Definition of function someFunction. *
// This function demonstrates how exit() can be used to end *
// a program from a function other than main. This is not *
// considered good programming practice and should normally *
// be done only to detect fatal error conditions that cause the *
// program to stop. *
//**************************************************************
void someFunction()
{
   cout << "This program terminates with the exit function.\n";
   cout << "Bye!\n";
   exit(EXIT_FAILURE);
   cout << "This message will never be displayed!\n";
   cout << "Because the program has already terminated.\n";
}
```

Program Output

This program terminates with the exit function.
Bye!

To use the exit function, be sure to include the cstdlib header file. Notice the function takes an integer argument. This argument is the exit code you wish your program to pass back to the computer's operating system. This code is sometimes used outside of the program by the operating system or the user of a program. In Figure 6-29, the exit code zero is passed, which commonly indicates a successful exit. If you are unsure which code to use with the exit function, there are two named constants, EXIT_FAILURE and EXIT_SUCCESS, defined in cstdlib for you to use. The constant EXIT_FAILURE is defined as the
