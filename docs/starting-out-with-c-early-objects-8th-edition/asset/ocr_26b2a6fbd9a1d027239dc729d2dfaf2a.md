# Program 6-18 (continued)

```
6 // Global constants
7 const double PAY_RATE = 22.55; // Hourly pay rate
8 const double BASE_HOURS = 40.0; // Max non-overtime hours
9 const double OT_MULTIPLIER = 1.5; // Overtime multiplier
10
11 // Function prototypes
12 double getBasePay(double);
13 double getOvertimePay(double);
14
15 int main()
16 {
17 double hours, // Hours worked
18 basePay, // Base pay
19 overtimePay = 0.0, // Overtime pay
20 totalPay; // Total pay
21
22 // Get the number of hours worked
23 cout << "How many hours did you work? ";
24 cin >> hours;
25
26 // Get the amount of base pay
27 basePay = getBasePay(hours);
28
29 // Get overtime pay, if any
30 if (hours > BASE_HOURS)
31 overtimePay = getOvertimePay(hours);
32
33 // Calculate the total pay
34 totalPay = basePay + overtimePay;
35
36 // Display the pay
37 cout << setprecision(2) << fixed << showpoint;
38 cout << "Base pay $" << setw(7) << basePay << endl;
39 cout << "Overtime pay $" << setw(7) << overtimePay << endl;
40 cout << "Total pay $" << setw(7) << totalPay << endl;
41 return 0;
42 }
43
44 /******************************************************************
45 * getBasePay
46 * This function uses the hours worked value passed in to
47 * compute and return an employee's pay for non-overtime hours.*
48 ******************************************************************/
49 double getBasePay(double hoursWorked)
50 {
51 double basePay;
52
53 if (hoursWorked > BASE_HOURS)
54 basePay = BASE_HOURS * PAY_RATE;
55 else
56 basePay = hoursWorked * PAY_RATE;
57
58 return basePay;
59 }
```