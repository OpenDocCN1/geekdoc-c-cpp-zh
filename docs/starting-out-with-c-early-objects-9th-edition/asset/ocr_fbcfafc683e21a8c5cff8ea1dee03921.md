```
Program 5-14 (continued)
5 #include <iostream>
6 #include <cmath>
7 using namespace std;
8
9 int main()
10 {
11 double number;
12
13 cout << "Enter 5 positive numbers separated by spaces and \n"
14 << "I will find their square roots: ";
15
16 for (int count = 1; count <= 5; count++)
17 {
18 cin >> number;
19 if (number >= 0.0)
20 {
21 cout << "\nThe square root of " << number << " is "
22 << sqrt(number);
23 }
24 else
25 { cout << "\n\n" << number << " is negative. "
26 << "I cannot find the square root \n"
27 << "of a negative number. The program is terminating.\n";
28 break;
29 }
30 }
31 return 0;
32 }
```

**Program Output with Example Input Shown in Bold**

Enter 5 positive numbers separated by spaces and
I will find their square roots: **12 15 -17 19 31**[Enter]

The square root of 12 is 3.4641
The square root of 15 is 3.87298

-17 is negative. I cannot find the square root
of a negative number. The program is terminating.

# Using break in a Nested Loop

In a nested loop, the break statement only interrupts the loop it is placed in. The following program segment displays five rows of asterisks on the screen. The outer loop controls the number of rows, and the inner loop controls the number of asterisks in each row. The inner loop is designed to display twenty asterisks, but the break statement stops it during the eleventh iteration.