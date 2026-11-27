Even though 15 divided by 6 is really 2.5, the .5 part of the result is discarded because we are dividing an integer by an integer. It doesn’t matter that parts is declared as a double because the fractional part of the result is discarded before the assignment takes place. In order for a division operation to return a floating-point value, at least one of the operands must be of a floating-point data type. For example, the previous code could be written as:

```
double parts;
parts = 15.0 / 6;
```

In this code the literal value 15.0 is interpreted as a floating-point number, so the division operation will return a floating-point number. The value 2.5 will be assigned to parts.

# 3.4 Overflow and Underflow

CONCEPT: When a variable is assigned a value that is too large or too small in range for that variable’s data type, the variable overflows or underflows.

Trouble can arise when a variable is being assigned a value that is too large for its type. Here is a statement where a, b, and c are all short integers:

```
a = b * c;
```

If b and c are set to values large enough, the multiplication will produce a number too big to be stored in a. To prepare for this, a should have been defined as an int, or a long int.

When a variable is assigned a number that is too large for its data type, it overflows. Likewise, assigning a value that is too small for a variable causes it to underflow. Program 3-9 shows what happens when an integer overflows or underflows. (The output shown is from a system with two-byte short integers.)

```
Program 3-9
1 // This program demonstrates integer overflow and underflow.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 // testVar is initialized with the maximum value for a short.
8 short testVar = 32767;
9
10 // Display testVar.
11 cout << testVar << endl;
12
13 // Add 1 to testVar to make it overflow.
14 testVar = testVar + 1;
15 cout << testVar << endl;
16 }
```