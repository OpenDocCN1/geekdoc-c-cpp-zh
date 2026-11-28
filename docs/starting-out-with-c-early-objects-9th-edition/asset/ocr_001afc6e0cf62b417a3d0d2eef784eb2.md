# Program 3-14 (continued)

```
14 cout << "(" << setw(5) << intValue << ")" << endl;
15 cout << "(" << setw(8) << doubleValue << ")" << endl;
16 cout << "(" << setw(16) << stringValue << ")" << endl;
17 return 0;
18 }
```

# Program Output

```
( 3928)
( 91.5)
( Jill Q. Jones)
```

Program 3-14 illustrates a number of important points:

+   - The field width of a floating-point number includes a position for the decimal point.
+   - The field width of a string includes all characters in the string, including spaces.
+   - The value printed in the field is right-justified by default. This means it is aligned with the right side of the print field, and any blanks that must be used to pad it are inserted in front of the value.

# The setprecision Manipulator

Floating-point values may be rounded to a number of *significant digits*, or *precision*, which is the total number of digits that appear before and after the decimal point. You can control the number of significant digits with which floating-point values are displayed by using the setprecision manipulator. Program 3-15 shows the results of a division operation displayed with different numbers of significant digits.

# Program 3-15

```
1 // This program demonstrates how the setprecision manipulator
2 // affects the way a floating-point value is displayed.
3 #include <iostream>
4 #include <iomanip> // Header file needed to use setprecision
5 using namespace std;
6
7 int main()
8 {
9 double number1 = 132.364, number2 = 26.91;
10 double quotient = number1 / number2;
11
12 cout << quotient << endl;
13 cout << setprecision(5) << quotient << endl;
14 cout << setprecision(4) << quotient << endl;
15 cout << setprecision(3) << quotient << endl;
16 cout << setprecision(2) << quotient << endl;
17 cout << setprecision(1) << quotient << endl;
18 return 0;
19 }
```