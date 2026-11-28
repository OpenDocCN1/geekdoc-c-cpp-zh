# Program 8-22 (continued)

```
20     for (index = 0; index < NUM_EMPS; index++)
21     {
22         cout << "Hours worked by employee #" << (index + 1) << ": ";
23         cin >> hours[index];
24         cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
25         cin >> payRate[index];
26     }
27
28     // Display each employee's gross pay
29     cout << "\nHere is the gross pay for each employee:\n";
30     cout << fixed << showpoint << setprecision(2);
31     for (index = 0; index < NUM_EMPS; index++)
32     {
33         grossPay = hours[index] * payRate[index];
34         cout << "Employee #" << (index + 1)
35              << ": $ " << setw(7) << grossPay << endl;
36     }
37     return 0;
}
```

# Program Output with Example Input Shown in Bold

```
Enter the hours worked and hourly pay rates of 5 employees.
Hours worked by employee #1: [10][Enter]
Hourly pay rate for employee #1: [9.75][Enter]
Hours worked by employee #2: [15][Enter]
Hourly pay rate for employee #2: [8.62][Enter]
Hours worked by employee #3: [20][Enter]
Hourly pay rate for employee #3: [10.50][Enter]
Hours worked by employee #4: [40][Enter]
Hourly pay rate for employee #4: [18.75][Enter]
Hours worked by employee #5: [40][Enter]
Hourly pay rate for employee #5: [15.65][Enter]

Here is the gross pay for each employee:
Employee #1: $ 97.50
Employee #2: $ 129.30
Employee #3: $ 210.00
Employee #4: $ 750.00
Employee #5: $ 626.00
```

Notice that Program 8-22 uses the following statements in lines 11 and 12 to define two vectors:

```
vector<int> hours(NUM_EMPS);    // Define a vector of integers
vector<double> payRate(NUM_EMPS); // Define a vector of doubles
```

Because the named constant NUM_EMPS equals 5, both vectors are defined with the starting size 5. The program uses the following loop in lines 20 through 26 to store a value in each element of both vectors: