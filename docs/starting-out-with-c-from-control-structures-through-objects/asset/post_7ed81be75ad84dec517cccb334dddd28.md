
Overloading is also convenient when there are similar functions that use a different number of parameters. For example, consider a program with functions that return the sum of integers. One returns the sum of two integers, another returns the sum of three integers, and yet another returns the sum of four integers. Here are their function headers:

```
int sum(int num1, int num2);
int sum(int num1, int num2, int num3);
int sum(int num1, int num2, int num3, int num4);
```

Because the number of parameters is different in each, they all may be used in the same program. Program 6-28 is an example that uses two functions, each named `calcWeeklyPay`, to determine an employee's gross weekly pay. One version of the function uses an `int` and a `double` parameter, while the other version only uses a `double` parameter.

## Program 6-28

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
   double hourlyRate; // Hourly pay rate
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
      case 'h' : cout << "How many hours were worked? ";
      cin >> worked;
      cout << "What is the hourly pay rate? ";
      cin >> hourlyRate;
      cout << "The gross weekly pay is $";
      cout << calcWeeklyPay(worked, hourlyRate) << endl;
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
//**************************************************************
// Definition of function getChoice.
// The parameter letter is a reference to a char.
// This function asks the user for an H or an S and returns
// the validated input.
//**************************************************************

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
//**************************************************************
// Definition of overloaded function calcWeeklyPay.
// This function calculates the gross weekly pay of
// an hourly paid employee. The parameter hours holds the
// number of hours worked. The parameter payRate holds the
// hourly pay rate. The function returns the weekly salary.
//**************************************************************

Program 6-28 (continued)

81
82     double calcWeeklyPay(int hours, double payRate)
83     {
84         return hours * payRate;
85     }
86
87     //********************************************************************
88     // Definition of overloaded function calcWeeklyPay.              *
89     // This function calculates the gross weekly pay of a            *
90     // salaried employee. The parameter holds the employee's       *
91     // annual salary. The function returns the weekly salary.        *
92     //********************************************************************

93

94     double calcWeeklyPay(double annSalary)
95     {
96         return annSalary / 52;
97     }
```

Program Output with Example Input Shown in Bold
Do you want to calculate the weekly pay of
(H) an hourly paid employee, or
(S) a salaried employee?
Enter your choice (H or S): H [Enter]
How many hours were worked? 40 [Enter]
What is the hourly pay rate? 18.50 [Enter]
The gross weekly pay is $740.00

Program Output with Example Input Shown in Bold
Do you want to calculate the weekly pay of
(H) an hourly paid employee, or
(S) a salaried employee?
Enter your choice (H or S): S [Enter]
What is the annual salary? 68000.00 [Enter]
The gross weekly pay is $1307.69

## 6.15 The exit() Function

CONCEPT: The exit() function causes a program to terminate, regardless of which function or control mechanism is executing.

A C++ program stops executing when the return statement in function main is encountered. When other functions end, however, the program does not stop. Control of the program goes back to the place immediately following the function call. Sometimes, rare circumstances make it necessary to terminate a program in a function other than main. To accomplish this, the exit function is used.

When the exit function is called, it causes the program to stop, regardless of which function contains the call. Program 6-29 demonstrates its use.

### Program 6-29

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

/***************************************************************
 * This function simply demonstrates that exit can be used *
 * to terminate a program from a function other than main. *
 ***************************************************************/
void function()
{
	cout << "This program terminates with the exit function.\n";
	cout << "Bye!\n";
	exit(0);
	cout << "This message will never be displayed.\n";
	cout << "Because the program has already terminated.\n";
}
```

### Program Output

This program terminates with the exit function.
Bye!

To use the exit function, you must include the cstdlib header file. Notice the function takes an integer argument. This argument is the exit code you wish the program to pass back to the computer's operating system. This code is sometimes used outside of the program to indicate whether the program ended successfully or as the result of a failure. In Program 6-29, the exit code zero is passed, which commonly indicates a successful exit. If you are unsure which code to use with the exit function, there are two named constants, EXIT_FAILURE and EXIT_SUCCESS, defined in cstdlib for you to use. The constant EXIT_FAILURE is defined as the termination code that commonly represents an unsuccessful exit under the current operating system. Here is an example of its use:

```
exit(EXIT_FAILURE);
```

The constant EXIT_SUCCESS is defined as the termination code that commonly represents a successful exit under the current operating system. Here is an example:

```
exit(EXIT_SUCCESS);
```

> NOTE: Generally, the exit code is important only if you know it will be tested outside the program. If it is not used, just pass zero, or EXIT_SUCCESS.

> WARNING! The exit() function unconditionally shuts down your program. Because it bypasses a program's normal logical flow, you should use it with caution.

## Checkpoint

myprogramminglab www.myprogramminglab.com

### 6.24 What is the output of the following program?

```
#include <iostream>
#include <cstdlib>
using namespace std;

void showVals(double, double);

int main()
{
   double x = 1.2, y = 4.5;
   showVals(x, y);
   return 0;
}

void showVals(double p1, double p2)
{
   cout << p1 << endl;
   exit(0);
   cout << p2 << endl;
}
```

### 6.25 What is the output of the following program?

```
#include <iostream>
using namespace std;

int manip(int);
int manip(int, int);
int manip(int, double);

int main()
{
   int x = 2, y = 4, z;
   double a = 3.1;

   z = manip(x) + manip(x, y) + manip(y, a);
   cout << z << endl;
   return 0;
}

int manip(int val)
{
   return val + val * 2;
}

int manip(int val1, int val2)
{
   return (val1 + val2) * 2;
}

int manip(int val1, double val2)
{
   return val1 * static_cast<int>(val2);
}
```
