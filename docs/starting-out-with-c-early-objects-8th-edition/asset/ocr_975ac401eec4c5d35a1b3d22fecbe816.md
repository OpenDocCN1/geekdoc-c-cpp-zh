# Program 8-30 (continued)

```
for (index = 0; index < NUM_EMPS; index++)
{
    cout << "\n Hours worked by employee #" << (index + 1);
    cout << ": ";
    cin >> workers[index].hours;
    cout << "Hourly pay rate for employee #";
    cout << (index + 1) << ": ";
    cin >> workers[index].payRate;
}
// Display each employee's gross pay
cout << "\nHere is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < NUM_EMPS; index++)
{
    grossPay = workers[index].hours * workers[index].payRate;
    cout << "Employee #" << (index + 1);
    cout << ": $" << setw(7) << grossPay << endl;
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

Enter the hours worked and hourly pay rates of 3 employees.
Hours worked by employee #1: 10[Enter]
Hourly pay rate for employee #1: 9.75[Enter]

Hours worked by employee #2: 20[Enter]
Hourly pay rate for employee #2: 10.00[Enter]

Hours worked by employee #3: 40[Enter]
Hourly pay rate for employee #3: 20.00[Enter]

Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 200.00
Employee #3: $ 800.00

You can initialize an array of structures the same way you initialize an array of class objects, with a constructor. Here is the structure declaration from Program 8-30 modified to include a constructor. It accepts two arguments, but also has default values in case a structure variable is created without passing any values to the constructor.

```
struct PayInfo
{
    int hours;       // Hours worked
    double payRate;  // Hourly pay rate

    PayInfo(int h = 0, double p = 0.0)  // Constructor
    {   hours = h;
        payRate = p;
    }
};
```