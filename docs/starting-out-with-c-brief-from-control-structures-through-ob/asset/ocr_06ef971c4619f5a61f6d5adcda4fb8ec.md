```
Program 7-23
(continued)
22 for (index = 0; index < numEmployees; index++)
23 {
24     int tempHours; // To hold the number of hours entered
25     double tempRate; // To hold the payrate entered
26
27     cout << "Hours worked by employee #" << (index + 1);
28     cout << ": ";
29     cin >> tempHours;
30     hours.push_back(tempHours); // Add an element to hours
31     cout << "Hourly pay rate for employee #";
32     cout << (index + 1) << ": ";
33     cin >> tempRate;
34     payRate.push_back(tempRate); // Add an element to payRate
35 }
36
37 // Display each employee's gross pay.
38 cout << "Here is the gross pay for each employee:\n";
39 cout << fixed << showpoint << setprecision(2);
40 for (index = 0; index < numEmployees; index++)
41 {
42     double grossPay = hours[index] * payRate[index];
43     cout << "Employee #" << (index + 1);
44     cout << ": $" << grossPay << endl;
45 }
46
47 return 0;
48 }
```

```
Program Output with Example Input Shown in Bold
How many employees do you have? 3 [Enter]
Enter the hours worked by 3 employees and their hourly rates.
Hours worked by employee #1: 40 [Enter]
Hourly pay rate for employee #1: 12.63 [Enter]
Hours worked by employee #2: 25 [Enter]
Hourly pay rate for employee #2: 10.35 [Enter]
Hours worked by employee #3: 45 [Enter]
Hourly pay rate for employee #3: 22.65 [Enter]
Here is the gross pay for each employee:
Employee #1: $505.20
Employee #2: $258.75
Employee #3: $1019.2
```

Notice that in lines 40 through 45 the second loop, which calculates and displays each employee's gross pay, uses the [] operator to access the elements of the hours and payRate vectors.

```
for (index = 0; index < numEmployees; index++)
{
    double grossPay = hours[index] * payRate[index];
    cout << "Employee #" << (index + 1);
    cout << ": $" << grossPay << endl;
}
```