the return value on the screen. This allows you to see how the function performs in isolation from the rest of the program it will eventually be part of. Program 6-31 is a driver for testing the showFees function in the health club membership program.

# Program 6-31

```
1 // This program is a driver for testing the showFees function.
2 #include <iostream>
3 #include <string>
4 using namespace std;
5
6 // Function prototype
7 void showFees(string, double, int);
8
9 int main()
10 {
11 cout << "Calling the showFees function with arguments "
12 << "Adult, 120.0, 3.\n";
13 showFees("Adult", 120.0, 3);
14
15 cout << "Calling the showFees function with arguments "
16 << "Child, 60.0, 2.\n";
17 showFees("Child", 60.0, 2);
18
19 cout << "Calling the showFees function with arguments "
20 << "Senior, 100.0, 4.\n";
21 showFees("Senior", 100.0, 4);
22
23 return 0;
24 }
25
26 ******************************************************************
27 * showFees
28 * This function uses the membership type, monthly
29 * rate and number of months passed to it as arguments
30 * to compute and print a member's total charges.
31 ******************************************************************/
32 void showFees(string memberType, double rate, int months)
33 {
34 cout << endl
35 << "Membership Type : " << memberType << " "
36 << "Monthly rate $" << rate << endl
37 << "Number of months: " << months << endl
38 << "Total charges : $" << (rate * months)
39 << endl << endl;
40 }
```

# Program Output

Calling the showFees function with arguments Adult, 120.0, 3.

Membership Type : Adult Monthly rate $120
Number of months: 3
Total charges : $360
(program output continues)