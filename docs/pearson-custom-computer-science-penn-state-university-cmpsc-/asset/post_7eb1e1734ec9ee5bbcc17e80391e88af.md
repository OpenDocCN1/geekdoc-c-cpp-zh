
## Functions

```
int square(int number)
{
   return number * number;
}
```

```
//********************************************************************
// Definition of overloaded function square.                         *
// This function uses a double parameter, number. It returns         *
// the square of number as a double.                                 *
//********************************************************************
```

```
double square(double number)
{
   return number * number;
}
```

**Program Output with Example Input Shown In Bold**
Enter an integer and a floating-point value: **12 4.2 [Enter]**
Here are their squares: 144 and 17.64

Here are the headers for the square functions used in Program 27:

- int square(int number)
- double square(double number)

In C++, each function has a signature. The *function signature* is the name of the function and the data types of the function's parameters in the proper order. The square functions in Program 27 would have the following signatures:

- square(int)
- square(double)

When an overloaded function is called, C++ uses the function signature to distinguish it from other functions with the same name. In Program 27, when an int argument is passed to square, the version of the function that has an int parameter is called. Likewise, when a double argument is passed to square, the version with a double parameter is called.

Note that the function's return value is not part of the signature. The following functions could not be used in the same program because their parameter lists aren't different.

```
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

```
int sum(int num1, int num2)
int sum(int num1, int num2, int num3)
int sum(int num1, int num2, int num3, int num4)
```

Because the number of parameters is different in each, they all may be used in the same program. Program 28 is an example that uses two functions, each named calcWeeklyPay, to determine an employee's gross weekly pay. One version of the function uses an int and a double parameter, while the other version only uses a double parameter.

### Program 28

```
// This program demonstrates overloaded functions to calculate
// the gross weekly pay of hourly paid or salaried employees.

#include <iostream>
#include <iomanip>

using namespace std;


// Function prototypes
void getChoice(char &);
double calcWeeklyPay(int, double);
double calcWeeklyPay(double);

int main()
{
   char selection; // Menu selection
   int worked; // Hours worked
   double rate; // Hourly pay rate
   double yearly; // Yearly salary

   // Set numeric output formatting.
   cout << fixed << showpoint << setprecision(2);

   // Display the menu and get a selection.
   cout << "\nDo you want to calculate the weekly pay of\n";
   cout << "(H) an hourly paid employee, or \n";
   cout << "(S) a salaried employee?\n";
   getChoice(selection);

   // Process the menu selection.
   switch (selection)
   {
      // Hourly paid employee
      case 'H' :
         cout << "How many hours were worked? ";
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
         break;
   }
   return 0;
}
```

```
// Definition of function getChoice. *
// The parameter letter is a reference to a char. *
// This function asks the user for an H or an S and returns *
// the validated input. *
//
void getChoice(char & letter)
{
   // Get the user's selection.
   cout << "Enter your choice (H or S): ";
   cin >> letter;

   // Validate the selection.
   while (letter != 'H' && letter != 'h' &&
          letter != 'S' && letter != 's')
   {
      cout << "Please enter H or S: ";
      cin >> letter;
   }
}
```

```
// Definition of overloaded function calcWeeklyPay. *
// This function calculates the gross weekly pay of *
// an hourly paid employee. The parameter hours holds the *
// number of hours worked. The parameter payRate holds the *
// hourly pay rate. The function returns the weekly salary. *
//
double calcWeeklyPay(int hours, double payRate)
{
   return hours * payRate;
}

//**********************************************************************
// Definition of overloaded function calcWeeklyPay.      *
// This function calculates the gross weekly pay of      *
// a salaried employee. The parameter holds the employee's *
// annual salary. The function returns the weekly salary.   *
//**********************************************************************

double calcWeeklyPay(double annSalary)
{
   return annSalary / 52;
}
```

**Program Output with Example Input Shown In Bold**

Do you want to calculate the weekly pay of
(H) an hourly paid employee, or
(S) a salaried employee?
Enter your choice (H or S): H [Enter]
How many hours were worked? 40 [Enter]
What is the hourly pay rate? 18.50 [Enter]
The gross weekly pay is $740.00

**Program Output with Example Input Shown In Bold**

Do you want to calculate the weekly pay of
(H) an hourly paid employee, or
(S) a salaried employee?
Enter your choice (H or S): S [Enter]
What is the annual salary? 68000.00 [Enter]
The gross weekly pay is $1307.69

### 15 The exit() Function

CONCEPT: The exit() function causes a program to terminate, regardless of which
function or control mechanism is executing.

A C++ program stops executing when the return statement in function main is encountered.
When other functions end, however, the program does not stop. Control of the
program goes back to the place immediately following the function call. Sometimes, rare
circumstances make it necessary to terminate a program in a function other than main. To
accomplish this, the exit function is used.

When the exit function is called, it causes the program to stop, regardless of which function
contains the call. Program 29 demonstrates its use.

### Program 29

```
// This program shows how the exit function causes a program
// to stop executing.
#include <iostream>
#include <cstdlib> // Needed for the exit function
using namespace std;

void function(); // Function prototype

int main()
{
   function();
   return 0;
}

//***************************************************************
// This function simply demonstrates that exit can be used *
// to terminate a program from a function other than main. *
//***************************************************************
void function()
{
   cout << "This program terminates with the exit function.\n";
   cout << "Bye!\n";
   exit(0);
   cout << "This message will never be displayed\n";
   cout << "because the program has already terminated.\n";
}
```

**Program Output**

This program terminates with the exit function.
Bye!

To use the exit function, you must include the cstdlib header file. Notice the function takes an integer argument. This argument is the exit code you wish the program to pass back to the computer's operating system. This code is sometimes used outside of the program to indicate whether the program ended successfully or as the result of a failure. In Program 29, the exit code zero is passed, which commonly indicates a successful exit. If you are unsure which code to use with the exit function, there are two named constants, EXIT_FAILURE and EXIT_SUCCESS, defined in cstdlib for you to use. The constant EXIT_FAILURE is defined as the termination code that commonly represents an unsuccessful exit under the current operating system. Here is an example of its use:

```
exit(EXIT_FAILURE);
```

The constant EXIT_SUCCESS is defined as the termination code that commonly represents a successful exit under the current operating system. Here is an example:

```
exit(EXIT_SUCCESS);
```

> NOTE: Generally, the exit code is important only if you know it will be tested outside the program. If it is not used, just pass zero, or EXIT_SUCCESS.
