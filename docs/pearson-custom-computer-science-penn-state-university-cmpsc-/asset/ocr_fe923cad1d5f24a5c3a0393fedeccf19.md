# The fixed Manipulator

The setprecision manipulator can sometimes surprise you in an undesirable way. When the precision of a number is set to a lower value, numbers tend to be printed in scientific notation. For example, here is the output of Program 16 with larger numbers being input:

# Program 16

```
Program Output with Example Input Shown in Bold
Enter the sales for day 1: 145678.99 [Enter]
Enter the sales for day 2: 205614.85 [Enter]
Enter the sales for day 3: 198645.22 [Enter]
Sales Figures
Day 1: 1.4568e+005
Day 2: 2.0561e+005
Day 3: 1.9865e+005
Total: 5.4994e+005
```

Another stream manipulator, fixed, forces cout to print the digits in fixed-point notation, or decimal. Program 17 shows how the fixed manipulator is used.

# Program 17

```
1 // This program asks for sales figures for 3 days. The total
2 // sales are calculated and displayed in a table.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 int main()
8 {
9 double day1, day2, day3, total;
10
11 // Get the sales for each day.
12 cout << "Enter the sales for day 1: ";
13 cin >> day1;
14 cout << "Enter the sales for day 2: ";
15 cin >> day2;
16 cout << "Enter the sales for day 3: ";
17 cin >> day3;
18
19 // Calculate the total sales.
20 total = day1 + day2 + day3;
```