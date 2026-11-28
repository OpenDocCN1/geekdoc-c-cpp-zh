# Program 8-23 (continued)

```
// Input the payroll data
cout << "Enter the hours worked and hourly pay rates of the "
     << numEmployees << " employees.\n";

for (index = 0; index < numEmployees; index++)
{
   int tempHours;       // Number of hours entered
   double tempRate;     // Pay rate entered

   cout << "Hours worked by employee #" << (index + 1) << ": ";
   cin >> tempHours;
   hours.push_back(tempHours); // Add an element to hours
   cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
   cin >> tempRate;
   payRate.push_back(tempRate); // Add an element to payRate
}

// Display each employee's gross pay
cout << "\nHere is the gross pay for each employee:\n";
cout << fixed << showpoint << setprecision(2);
for (index = 0; index < numEmployees; index++)
{
   grossPay = hours[index] * payRate[index];
   cout << "Employee #" << (index + 1)
        << ": $ " << setw(7) << grossPay << endl;
}
return 0;
}
```

# Program Output with Example Input Shown in Bold

```
How many employees do you have? 3[Enter]
Enter the hours worked by 3 employees and their hourly rates.
Hours worked by employee #1: 40[Enter]
Hourly pay rate for employee #1: 12.63[Enter]
Hours worked by employee #2: 25[Enter]
Hourly pay rate for employee #2: 10.35[Enter]
Hours worked by employee #3: 45[Enter]
Hourly pay rate for employee #3: 22.65[Enter]

Here is the gross pay for each employee:
Employee #1: $ 505.20
Employee #2: $ 258.75
Employee #3: $1019.25
```

Notice that the Program 8-23 loop in lines 40 through 45, which calculates and displays each employee's gross pay, uses the [] operator to access the elements of the hours and payRate vectors. This is possible because the first loop in lines 25 through 36 already used the push_back member function to create the elements in the two vectors.