

| | | | 2 | 3 | 4 | | | | 7 | 6 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

If the width specified is less than the number of digits of a number being displayed, C++ simply ignores the specified width and displays the value by using the default. Formatting does not tamper with the value being displayed.

```
int a = 234;
cout.width(2);
cout << a;
```

| 2 | 3 | 4 |
|---|---|---|

Here, the width is less than the number of digits in the number a. C++ displays the complete value of the variable by ignoring the specified width.

The member function precision() is used to set the number of digits after the decimal point. By default, float values are displayed with six digits after the decimal point. The member function precision() enables us to have a say in displaying floating point numbers with the required numbers after the decimal point.

```
float f = 34.78986547;
cout << f;
```

| 3 | 4 | . | 7 | 8 | 9 | 8 | 6 | 5 |
|---|---|---|---|---|---|---|---|---|

```
cout.precision(2);
cout << f;
```

| 3 | 4 | . | 7 | 9 |
|---|---|---|---|---|

Only two digits are displayed after the decimal point. Note that the number is rounded off to the second digit after the decimal point. Unlike the width(), the precision() affects all the floating point values that are displayed after its call. However, we can set different precision for different values by explicitly calling the function. Consider the following segment of code:

```
float f = 12.4567, g = 67.6544;
cout.precision(2);
cout << f << "\n";
cout << g << "\n";
```

The value of f is displayed with two digits after the decimal point as 12.46 and the value of g is displayed with three digits after the decimal point as 67.654.

```
float f = 2376.00;
cout << f;
```

displays 2376 with the zeros after the decimal point truncated.

```
cout.precision(2);
cout << f;
```

In spite of the precision setting, here also, the value is displayed as 2376 with the zeros after the decimal point truncated. Later, we will learn to display the decimal point and the trailing zeros.

The member function fill() is used to pad the unused positions in the specified width for values with a desired character. This is normally used while printing amount in figures on cheques and demand drafts to prevent malicious tampering with the amounts.

```
int a = 2345;
cout.width(8);
cout.fill('*');
cout << a;
```

would display as:

| * | * | * | * | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|---|

Similar to the precision(), the fill() also affects all the values, which are displayed after its call.

When we display a value within a specified width, which is greater than the number of digits or characters of the value, irrespective of whether it is numeric or non-numeric, it occupies the right portion of the width. Normally we would prefer to display the numeric data to the right of the specified width (right justification) and strings to the left of the specified width (left justification) for better appealing of the outputs. When we need to display very small and very big floating point values, we prefer to use the exponential notation. These and many other formatting features are added to the display of outputs with the help of the flags of class ios.

The member function setf() is to set various flags, each of which will play a role in formatting the outputs. Since they are defined in the ios class, they are preceded by ios::. The list of them and their purpose are depicted in Table 17.1.

## EXAMPLE

- `cout.setf(ios::left);`
  enforces left justification.
- `cout.setf(ios::showpoint);`
  enforces the display of the decimal point in the case of floating values.
- `cout.setf(ios::showpos);`
  enforces the display of + sign before a positive number.

## Table 17.1 ios Flags

| Flags | Purpose |
|---|---|
| ios::left | Left-justify output |
| ios::right | Right-justify output |
| ios::internal | Padding after base indicator or sign |
| ios::fixed | Floating point notation (3487.567) |
| ios::scientific | Scientific notation (3.487567E3) |
| ios::dec | Decimal base |
| ios::oct | Octal base |
| ios::hex | Hexadecimal base |
| ios::showbase | Use base indicator on output |
| ios::showpoint | Use decimal point in Floating-point output |
| ios::showpos | Prefix positive numbers with '+' |
| ios::uppercase | Use uppercase letters for hexadecimal output |
| ios::unitbuf | Flush all streams after insertion |
| ios::stdio | Flush stdout and stderr after insertion |
| ios::skipws | Skip white space on input |

The member function unsetf() is the counterpart of the setf(). It is used to unset the flags which were set by the setf() member function.

## EXAMPLE

```
cout.unsetf(ios::left);
```

clears the flag ios::left and forces default justification.

```
cout.unsetf(ios::showpoint);
```

clears the flag ios::showpoint and as a result, suppresses the display of the decimal point in the case of floating point numbers with zeros after the decimal point.

## Program 17.3 To Illustrate Formatting Using ios Functions and Flags

```
#include <iostream.h>
struct emp
{
 int empno;
 char name[20];
 float salary;
};
int main(void)
{
 emp e[3] = {{121, "Nishu", 32300.00},
 {122, "Prashanth", 9450.98},
 {123, "Shyam", 14500.76}};
 cout << " List of Employees \n\n";
 cout << "Empno Name Salary" << "\n\n";
for(int i = 0; i < 2; i++)
{
    cout.width(10);
    cout.setf(ios::left);
    cout << e[i].empno;
    cout.width(10);
    cout.setf(ios::left);
    cout << e[i].name;
    cout.width(10);
    cout.setf(ios::right);
    cout.precision(2);
    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout << e[i].salary << "\n";
}
return 0;
}
```

## Input-Output:

| Empno | Name | Salary |
|---|---|---|
| 121 | Nishu | 32300.00 |
| 122 | Prashanth | 9450.98 |
| 123 | Shyam | 14500.76 |

## Explanation

In Program 17.3, empno is left justified within the specified space of 10 columns. name is also left justified within the specified space of 10 columns. salary is right justified within the specified space of 10 columns and it is displayed in fixed notation with the number of digits after the decimal point specified as two and also the display of the decimal point is made mandatory even if it is not required with the help of the flag ios::showpoint. Note that salary of the employee Nishu is 32300.00 if the flag is not used, the salary would be displayed as 32300.

## 17.4.2 Manipulators

Manipulators offer much easier formatting facility. They provide all the features supported by the ios class functions but with increased degree of convenience. Unlike the ios class functions, the manipulators can be directly inserted into the stream. For this reason, the manipulators are preferred over the ios class functions especially while displaying columnar data.

The syntax of the usage of the manipulators is as follows:

```
cout << manipulator << data;
```

We can even have more than one manipulator to format a data item with the following general form:

```
cout << manipulator1 << manipulator2 << data;
```

Built-in manipulators: Following are the most frequently used built-in manipulators while formatting outputs. Since they are defined in the header file iomanip.h, the file has to be included as part of the program, which uses these, with the help of the preprocessor directive #include. The manipulator setw() is used to specify the width in which a value is to be displayed.

```
cout << setw(w) << data;
```

where w is the width in which data has to be displayed.

### EXAMPLE

```
int a = 1234;
cout << setw(6) << a << "\n";
```

The value of a is displayed in the specified width of six columns left justified. Note that the manipulator setw() is equivalent to the member function width() of ios class.

The manipulator setprecision() is used to specify the number of digits after the decimal point in the case of floating point numbers. The syntax of its usage is as follows:

```
cout << setprecision(d) << float_data;
```

where d is the number of digits to be displayed after the decimal point for the value float_data.

### EXAMPLE

```
float f = 34.5678;
cout << setprecision(2) << f << "\n";
```

The value of f is displayed with two digits after the decimal point.

Note that the manipulator setprecision() is equivalent to the member function precision() of ios class.

The manipulator setfill() is used to fill the unused positions of data item in the specified width with a character. The syntax of its usage is as follows:

```
cout << setw(w) << setfill(c) << data;
```

where w is the width in which the value data is displayed and the character c is used to fill the unused positions for the value data.

### EXAMPLE

```
int a = 5674;
cout << setw(6) << setfill('*') << a << "\n";
```

displays the value of a in six columns right justified with the two leading unused positions filled with the character *.

Note that the manipulator setfill() is equivalent to the member function fill() of ios class.

The manipulator setiosflags() is used to set various flags defined in the class ios. Each of which plays a role in formatting the outputs in different manner. We have already discussed them earlier. The syntax of its usage is as follows:

```
cout << setiosflags(iosflag) << data;
```

iosflag can be any flag defined in the class ios. It affects the display of the value data as per its definition.

