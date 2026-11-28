# Program 7-16

```
1 // This program demonstrates a union.
2 #include <iostream>
3 #include <iomanip>
4 using namespace std;
5 
6 union PaySource       // Declare a union
7 {
8     short hours;      // These two variables share
9     float sales;        // the same memory space
10 };
11 
12 int main()
13 {
14     const double COMMISSION_PCT = .10;
15 
16     PaySource employee1;   // employee1 is a PaySource union
17                       // This employee can have hours or
18                       // sales, but not both at once
19 
20     char  hourlyType;      // 'y' if hourly, 'n' if on commission
21     float payRate, grossPay;
22 
23     cout << fixed << showpoint << setprecision(2);
24     cout << "This program calculates either hourly wages or "
25      << "sales commission.\n";
26     cout << "Is this an hourly employee (y or n)? ";
27     cin >> hourlyType;
28 
29     if (hourlyType == 'y' || hourlyType == 'Y')   // Hourly employee
30 {
31         cout << "What is the hourly pay rate? ";
32         cin >> payRate;
33         cout << "How many hours were worked? ";
34         cin >> employee1.hours;
35         grossPay = employee1.hours * payRate;
36         cout << "Gross pay: $" << grossPay << endl;
37 }
38     else                // Commission employee
39 {
40         cout << "What are the total sales for this employee? ";
41         cin >> employee1.sales;
42         grossPay = employee1.sales * COMMISSION_PCT;
43         cout << "Gross pay: $" << grossPay << endl;
44 }
45     return 0;
46 }
```