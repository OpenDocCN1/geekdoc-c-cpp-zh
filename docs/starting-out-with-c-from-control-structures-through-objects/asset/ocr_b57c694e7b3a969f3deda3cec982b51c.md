# Program 7-21

```
1 // This program stores, in two vectors, the hours worked by 5
2 // employees, and their hourly pay rates.
3 #include <iostream>
4 #include <iomanip>
5 #include <vector> // Needed to define vectors
6 using namespace std;
7
8 int main()
9 {
10 const int NUM_EMPLOYEES = 5; // Number of employees
11 vector<int> hours(NUM_EMPLOYEES); // A vector of integers
12 vector<double> payRate(NUM_EMPLOYEES); // A vector of doubles
13 int index; // Loop counter
14
15 // Input the data.
16 cout << "Enter the hours worked by " << NUM_EMPLOYEES;
17 cout << " employees and their hourly rates.\n";
18 for (index = 0; index < NUM_EMPLOYEES; index++)
19 {
20 cout << "Hours worked by employee #" << (index + 1);
21 cout << ": ";
22 cin >> hours[index];
23 cout << "Hourly pay rate for employee #";
24 cout << (index + 1) << ": ";
25 cin >> payRate[index];
26 }
27
28 // Display each employee's gross pay.
29 cout << "\nHere is the gross pay for each employee:\n";
30 cout << fixed << showpoint << setprecision(2);
31 for (index = 0; index < NUM_EMPLOYEES; index++)
32 {
33 double grossPay = hours[index] * payRate[index];
34 cout << "Employee #" << (index + 1);
35 cout << ": $" << grossPay << endl;
36 }
37
38 return 0;
39 }
```

# Program Output with Example Input Shown in Bold

Enter the hours worked by 5 employees and their hourly rates.
Hours worked by employee #1: 10[Enter]
Hourly pay rate for employee #1: 9.75[Enter]
Hours worked by employee #2: 15[Enter]
Hourly pay rate for employee #2: 8.62[Enter]
Hours worked by employee #3: 20[Enter]
Hourly pay rate for employee #3: 10.50[Enter]
Hours worked by employee #4: 40[Enter]
Hourly pay rate for employee #4: 18.75[Enter]
Hours worked by employee #5: 40[Enter]
Hourly pay rate for employee #5: 15.65[Enter]
(program output continues)