of the payroll program, uses parallel arrays. An array stores the hours worked by each employee and a double array stores each employee's hourly pay rate.

# Program 8-13

```
// This program stores employee hours worked and hourly pay rates
// in two parallel arrays.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
 const int NUM_EMPS = 5;
 int hours[NUM_EMPS]; // define 2 parallel arrays
 double payRate[NUM_EMPS];
 double grossPay;

 // Get employee data.
 cout << "Enter the hours worked and hourly pay rates of "
 << NUM_EMPS << " employees.\n";

 for (int index = 0; index < NUM_EMPS; index++)
 {
 cout << "Hours worked by employee #" << (index + 1) << ": ";
 cin >> hours[index];
 cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
 cin >> payRate[index];
}
```