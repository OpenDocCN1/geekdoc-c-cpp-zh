| log | y = log(x); | Returns the natural logarithm of the argument. The return type and the argument are doubles. |
| --- | --- | --- |
| log10 | y = log10(x); | Returns the base-10 logarithm of the argument. The return type and the argument are doubles. |
| pow | y = pow(x, z); | Returns the first argument raised to the power of the second one. |
| round | y = round(x); | Returns the argument rounded to the nearest whole number. The return value is an integer. |
| sin | y = sin(x); | Returns the sine of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |
| sqrt | y = sqrt(x); | Returns the square root of the argument. The return type and argument are doubles. The argument must be zero or greater. |
| tan | y = tan(x); | Returns the tangent of the argument. The argument should be an angle expressed in radians. The return type and the argument are doubles. |

With the exception of the abs and round functions, all of the functions listed in Table 3-13 take one or more double arguments and return a double value. However, most C++ compilers allow them to be called with int arguments as well. So, for example, both of the following will work to print the square root of 30.

```
cout << sqrt(30.0); // Displays 5.47723
cout << sqrt(30); // Displays 5.47723
```

Program 3-29 shows the sqrt function being used to find the hypotenuse of a right triangle. The program uses the following formula, taken from the Pythagorean theorem:

$c = \sqrt{a^2 + b^2}$

In the formula, c is the length of the hypotenuse, and a and b are the lengths of the other sides of the triangle.

# Program 3-29

```
1 // This program inputs the lengths of the two sides of a right
2 // triangle, then calculates and displays the length of the hypotenuse.
3
4 #include <iostream>
5 #include <cmath> // Header file needed to use the sqrt function
6 using namespace std;
7
8 int main()
9 {
10 double a, b, c;
11
```