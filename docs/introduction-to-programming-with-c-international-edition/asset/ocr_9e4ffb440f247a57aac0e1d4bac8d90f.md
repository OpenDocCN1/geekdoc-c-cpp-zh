# 6.17 (Equilateral Triangle validation and perimeter) Implement the following two functions:

```
```cpp
// Returns true if all the sides of the triangle
// are same.
bool isValid(double side1, double side2, double side3)
```
```

```
```cpp
// Returns the perimeter of an equilateral triangle.
double perimeter(double side1)
```
```

The formula for computing the perimeter is perimeter = 3 * side. Write a test program that reads three sides for a triangle and computes the perimeter if the input is valid. Otherwise, display that the input is invalid.

# 6.18 (Modify the gcd function) Listing 6.4, GreatestCommonDivisorFunction.cpp, provides the gcd(int n1, int n2) function for calculating the GCD of two numbers. Modify this function to calculate Least Common Multiple (LCM) of two numbers.

# **6.19 (Reverse Armstrong number) Write a test program that prompts the user to enter an integer and checks whether it is an Armstrong integer. If it is an Armstrong number, the program reverses the digits of the integer and checks whether the reversed integer is also an Armstrong number. Otherwise, display that the integer entered by the user is not an Armstrong number.

# **6.20 (Geometry: point position) Programming Exercise 3.29 shows how to test whether a point is on the left side of a directed line, right, or on the same line. Write the following functions:

```
```cpp
/*
 * Return true if point (x2, y2) is on the left side of the
 * directed line from (x0, y0) to (x1, y1) */
bool leftOfTheLine(double x0, double y0, double x1, double y1,
 double x2, double y2)
```
```

```
```cpp
/*
 * Return true if point (x2, y2) is on the same
 * line from (x0, y0) to (x1, y1) */
bool onTheSameLine(double x0, double y0, double x1, double y1,
 double x2, double y2)
```
```

```
```cpp
/*
 * Return true if point (x2, y2) is on the
 * line segment from (x0, y0) to (x1, y1) */
bool onTheLineSegment(double x0, double y0, double x1, double y1,
 double x2, double y2)
```
```

Write a program that prompts the user to enter the three points for p0, p1, and p2 and displays whether p2 is on the left of the line from p0 to p1, right, the same line, or on the line segment. Here are some sample runs:

Enter three points for p0, p1, and p2: 1 1 2 2 1.5 1.5 -Enter- (1.5, 1.5) is on the line segment from (1.0, 1.0) to (2.0, 2.0)

Enter three points for p0, p1, and p2: 1 1 2 2 3 3 -Enter- (3.0, 3.0) is on the same line from (1.0, 1.0) to (2.0, 2.0)

Enter three points for p0, p1, and p2: 1 1 2 2 1 1.5 -Enter- (1.0, 1.5) is on the left side of the line from (1.0, 1.0) to (2.0, 2.0)