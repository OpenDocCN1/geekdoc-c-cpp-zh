```
11    cout << "employee's hourly pay rate: ";
12    cin >> employee.payrate;
13
14    // Calculate the employee's gross pay
15    grosspay = employee.hours * employee.payrate;
16
17    // Display the results
18    cout << "Here is the employee's payroll data:\n";
19    cout << "Name: " << employee.name << endl;
20    cout << "Employee Number: " << employee.number << endl;
21    cout << "Hours worked: " << employee.hours << endl;
22    cout << "Hourly pay rate: " << employee.payrate << endl;
23    cout << "Gross Pay: $" << grosspay << endl;
24    return 0;
25 }
```

```
Program Output with Example Input Shown in Bold
Enter the employee's name: 234JMark[Enter]
Enter the employee's number: 12345[Enter]
Hours worked this week: 40[Enter]
Employee's hourly pay rate: 12.50[Enter]
Here is the employee's payroll data:
Name: Mark
Employee number: 234J
Hours worked: 40.0
Hourly pay rate: 12.5
Gross pay: 500.00
```

In Program 7.14 the variable employee is defined in line 17 to be an instance of a Payroll structure. Its five data members can then be accessed with the dot operator through the name of the variable. For example, in line 22 the following statement reads a value into the variable's employee member:

```
cin >> employee.hours; // Correct
```

It would have been wrong to try to access this member through the name of the structure type.

```
cin >> Payroll.hours; // Wrong!
```

# Displaying and Comparing Structure Variables

In Program 7.14 each member of the employee