
The output created by Program 3-18, as we directed, allows a maximum of five significant digits to be displayed and is printed right justified in a field width of eight characters. However, the result is clearly not what is desired. In just a moment, we'll look at another manipulator that provides additional control over the format of the output.

## The fixed Manipulator

If a number is too large to print using the number of digits specified with `setprecision`, many systems print it in scientific notation. For example, here is the output of Program 3-18 with larger numbers being input.

```
Enter the sales for day 1: 145678.99[Enter]
Enter the sales for day 2: 205614.85[Enter]
Enter the sales for day 3: 198645.22[Enter]
----------------------------------------
Sales Figures
Day 1: 1.4568e+005
Day 2: 2.0561e+005
Day 3: 1.98645e+005
Total: 5.4994e+005
```

To prevent this, you can use another stream manipulator, `fixed`, which indicates that floating-point output should be printed in `fixed-point`, or decimal, `notation`.

```
cout << fixed;
```

What is perhaps most important about the `fixed` manipulator, however, is that when it is used in conjunction with the `setprecision` manipulator `setprecision` behaves in a new way. It specifies the number of digits to be displayed after the decimal point of a floating-point number, rather than the total number of digits to be displayed. This is usually what we want. For example, if we rewrite line 25 of Program 3-18 as

```
cout << fixed << setprecision(2);
```

and rerun the program using the same sample data, we get the following results:

```
Enter the sales for day 1: 321.57[Enter]
Enter the sales for day 2: 269.60[Enter]
Enter the sales for day 3: 307.00[Enter]
----------------------------------------
Sales Figures
Day 1: 321.57
Day 2: 269.60
Day 3: 307.00
Total: 898.17
```

By using `fixed` and `setprecision` together, we get the desired output. Notice in this case, however, we set the precision to 2, the number of decimal places we wish to see, not to 5.

## The showpoint Manipulator

By default, floating-point numbers are displayed without trailing zeroes, and floating-point numbers with no fractional part are displayed without a decimal point. For example, this code

```
double x = 456.0;
cout << x << endl;
```

will just display 456, and nothing more.

Another useful manipulator, showpoint, allows these defaults to be overridden. When showpoint is used, it indicates that a decimal point and decimal digits should be printed for a floating-point number, even if the value being displayed has no decimal digits. Here is the same code with the addition of the showpoint manipulator.

```
double x = 456.0;
cout << showpoint << x << endl;
```

It displays the following output:

456.000

Three zeros are shown because six significant digits are displayed if we do not specify how many decimal digits we want. We can use the fixed, showpoint, and setprecision manipulators together, as shown below, for even more control over how the output looks.

```
double x = 456.0;
cout << fixed << showpoint << setprecision(2) << x << endl;
```

This version of the code produces the following output:

456.00

Program 3-19 further illustrates the use of these manipulators. As with setprecision, the fixed and showpoint manipulators remain in effect until the programmer explicitly changes them.

## Program 3-19

```
// This program illustrates the how the showpoint, setprecision, and
// fixed manipulators operate both individually and when used together.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   double x = 6.0;

   cout << x << endl;
   cout << showpoint << x << endl;
   cout << setprecision(2) << x << endl;
   cout << fixed << x << endl;
   return 0;
}
```

## Program Output

6
6.00000
6.000
6.0
6.00

When x is printed the first time, in line 11, none of the manipulators have been set yet. Therefore, since the value being displayed requires no decimal digits, only the number 6 is displayed. When x is printed the second time, in line 12, the showpoint manipulator has been set, so a decimal point followed by zeroes is displayed. However, since the setprecision manipulator has not yet been set, we have no control over how many zeroes are to be printed, and 6.00000 is displayed. When x is printed the third time, in line 13, the setprecision manipulator has been set. However, because the fixed manipulator has not yet been set, setprecision(2) indicates that two significant digits should be shown, and 6.0 is displayed. Finally, when x is printed the final time, in line 14, the fixed and setprecision manipulators have both been set, specifying that exactly two decimal digits are to be printed, so 6.00 is displayed.

Actually, when the fixed and setprecision manipulators are both used, it is not necessary to use the showpoint manipulator. For example,

```
cout << fixed << setprecision(2);
```

will automatically display a decimal point before the two decimal digits. However, many programmers prefer to use it anyway as shown here:

```
cout << fixed << showpoint << setprecision(2);
```

## The left and right Manipulators

Normally, as you have seen, output is right-justified. This means if the field it prints in is larger than the value being displayed, it is printed on the far right of the field, with leading blanks. There are times when you may wish to force a value to print on the left side of its field, padded by blanks on the right. To do this you can use the left manipulator. It remains in effect until you use a right manipulator to set it back. These manipulators can be used with any type of value, even a string. Program 3-20 illustrates the left and right manipulators. It also illustrates that the fixed, showpoint, and setprecision manipulators have no effect on integers, only on floating-point numbers.

## Program 3-20

```
// This program illustrates the use of the left and right manipulators.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
#include <string> // Header file needed to use string objects
using namespace std;

int main()
{
   string month1 = "January",
          month2 = "February",
          month3 = "March";

   int days1 = 31,
       days2 = 28,
       days3 = 31;

   double high1 = 22.6,
          high2 = 37.4,
          high3 = 53.9;
```

```
Program 3-20 (continued)

20    cout << fixed << showpoint << setprecision(1);
21    cout << "Month   Days   High\n";
22
23    cout << left << setw(12) << month1
24         << right << setw(4) << days1 << setw(9) << high1 << endl;
25    cout << left << setw(12) << month2
26         << right << setw(4) << days2 << setw(9) << high2 << endl;
27    cout << left << setw(12) << month3
28         << right << setw(4) << days3 << setw(9) << high3 << endl;
29
30    return 0;
31 }
32
```

| Month | Days | High |
|---|---|---|
| January | 31 | 22.6 |
| February | 28 | 37.4 |
| March | 31 | 53.9 |

Chapter 13 introduces additional stream manipulators and output formatting methods. However, the manipulators we have covered in this chapter are normally sufficient to produce the output you desire. Table 3-12 summarizes these six manipulators.

| Stream Manipulator | Description |
|---|---|
| setw(n) | Sets a minimum print field width of size n for the next value output. |
| fixed | Displays floating-point numbers in fixed point (i.e., decimal) form. |
| showpoint | Causes a decimal point and trailing zeroes to be displayed for floating-point numbers, even if there is no fractional part. |
| setprecision(n) | Sets the precision of floating-point numbers. |
| left | Causes subsequent output to be left-justified. |
| right | Causes subsequent output to be right-justified. |

## Checkpoint

- 3.24 Write cout statements with stream manipulators that perform the following:
  - A) Display the number 34.789 in a field of nine spaces with two decimal places of precision.
  - B) Display the number 7.0 in a field of five spaces with three decimal places of precision. The decimal point and any trailing zeroes should be displayed.
  - C) Display the number 5.789e+12 in fixed-point notation.
  - D) Display the number 67 left-justified in a field of seven spaces.
