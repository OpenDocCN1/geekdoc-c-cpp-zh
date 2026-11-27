To store a value in an element that already exists in a vector, you may use the array subscript operator (). Program 8-22, which is a modification of Program 8-21, illustrates this.

# Program 8-22

```
// This program stores employee hours worked and hourly pay rates
// in vectors.
#include <iostream>
#include <iomanip>
#include <vector>
using namespace std; // Needed to use vectors

int main()
{
    const int NUM_EMPLOYEES = 5; // Number of employees
    vector <int> hours(NUM_EMPLOYEES); // Holds a vector of integers
    vector <double> payRate(NUM_EMPLOYEES); // Holds a vector of doubles
    double grossPay;
    int index; // Loop counter

    // Get employee work data
    cout << "Enter the hours worked and hourly pay rates of "
         << NUM_EMPLOYEES << " employees.\n";

    for (index = 0; index < NUM_EMPLOYEES; index++)
    {
        cout << "Hours worked for employee #" << (index + 1) << ": ";
        cin >> hours[index];
        cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
        cin >> payRate[index];
    }
    cout << payroll[index];
```