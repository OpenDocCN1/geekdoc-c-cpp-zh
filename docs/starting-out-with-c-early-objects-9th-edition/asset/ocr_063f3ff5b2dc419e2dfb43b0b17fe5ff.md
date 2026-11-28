When data items stored in two or more arrays are related in this fashion, the arrays are called parallel arrays. Program 8-15, which is a variation of the payroll program, uses parallel arrays. An int array stores the hours worked by each employee, and a double array stores each employee's hourly pay rate.

# Program 8-15

```
// This program stores employee hours worked
// and hourly pay rates in two parallel arrays.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const int NUM_EMPS = 5;
   int hours[NUM_EMPS];       // Define 2 parallel arrays
   double payRate[NUM_EMPS];
   double grossPay;

   // Get employee work data
   cout << "Enter the hours worked and hourly pay rates of "
        << NUM_EMPS << " employees. \n";
   for (int index = 0; index < NUM_EMPS; index++)
   {
      cout << "\nHours worked by employee #" << (index + 1) << ": ";
      cin >> hours[index];
      cout << "Hourly pay rate for this employee: $";
      cin >> payRate[index];
   }

   // Display each employee's gross pay
   cout << "\nHere is the gross pay for each employee:\n";
   cout << fixed << showpoint << setprecision(2);
   for (int index = 0; index < NUM_EMPS; index++)
   {
      grossPay = hours[index] * payRate[index];
      cout << "Employee #" << (index + 1);
      cout << ": $" << setw(7) << grossPay << endl;
   }
   return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the hours worked and hourly pay rates of 5 employees.
Hours worked by employee #1: 10[Enter]
Hourly pay rate for this employee: $9.75[Enter]
Hours worked by employee #2: 15[Enter]
Hourly pay rate for this employee: $8.65[Enter]
(program output continues)