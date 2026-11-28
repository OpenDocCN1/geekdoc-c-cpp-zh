
Program 3-10, which calculates the area of a circle, uses a named constant. It is defined on line 9 and used on line 19.

```cpp
// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
#include <cmath> // Needed for the pow function
using namespace std;

int main()
{
   const double PI = 3.14159; // PI is a named constant
   double area, radius;

   cout << "This program calculates the area of a circle.\n";

   // Get the radius
   cout << "What is the radius of the circle? ";
   cin >> radius;

   // Compute and display the area
   area = PI * pow(radius, 2);
   cout << "The area is " << area << endl;
   return 0;
}
```

### Program Output with Example Input Shown in Bold
This program calculates the area of a circle.
What is the radius of the circle? **10.0**[Enter]
The area is 314.159

### 3.17 Write statements using the const qualifier to create named constants for the following literal values:

| Constant Value | Description |
| :--- | :--- |
| 2.71828 | Euler's number (known in mathematics as e) |
| 5.256E5 | Number of minutes in a year |
| 32.2 | The gravitational acceleration constant (in feet per second²) |
| 9.8 | The gravitational acceleration constant (in meters per second²) |
| 1609 | Number of meters in a mile |

### 3.18 Complete the following program code segment so that it properly converts a speed entered in miles per hour to feet per second. One mile per hour is 1.467 feet per second.

```cpp
// Define a named constant called CONVERSION, whose value is 1.467.
double milesPerHour, feetPerSecond;

cout << "This program converts miles per hour to\n";
cout << "feet per second.\n";
cout << "Enter a speed in MPH: ";
cin >> milesPerHour;
// Insert a mathematical statement here to
// calculate feet per second and assign the result
// to the feetPerSecond variable.
cout << "That is " << feetPerSecond << " feet per second.\n";
```

## Multiple and Combined Assignment

**CONCEPT:** Multiple assignment means to assign the same value to several variables with one statement.

C++ allows you to assign a value to multiple variables at once. If a program has several variables, such as a, b, c, and d, and each variable needs to be assigned the same value, such as 12, the following statement may be written:

```cpp
a = b = c = d = 12;
```

The value 12 will be assigned to each variable listed in the statement. This works because the assignment operations are carried out from right to left. First 12 is assigned to d. Then d's value, now a 12, is assigned to c. Then c's value is assigned to b, and finally b's value is assigned to a.

Here is another example. After this statement executes, both store1 and store2 will hold the same value as begInv.

```cpp
store1 = store2 = begInv;
```

## Combined Assignment Operators

Quite often programs have assignment statements of the following form:

```cpp
number = number + 1;
```

The expression on the right side of the assignment operator gives the value of number plus 1. The result is then assigned to number, replacing the value previously stored there. Effectively, this statement adds 1 to number. In a similar fashion, the following statement subtracts 5 from number.

```cpp
number = number - 5;
```

If you have never seen this type of statement before, it might cause some initial confusion because the same variable name appears on both sides of the assignment operator. Table 3-8 shows other examples of statements written this way.

### Table 3-8 Assignment Statements that Change a Variable's Value (Assume x = 6)

| Statement | What It Does | Value of x After the Statement |
| :--- | :--- | :--- |
| x = x + 4; | Adds 4 to x | 10 |
| x = x - 3; | Subtracts 3 from x | 3 |
| x = x * 10; | Multiplies x by 10 | 60 |
| x = x / 2; | Divides x by 2 | 3 |
| x = x % 4 | Makes x the remainder of x / 4 | 2 |

Because these types of operations are so common in programming, C++ offers a special set of operators designed specifically for these jobs. Table 3-9 shows the combined assignment operators, also known as compound operators or arithmetic assignment operators.

### Table 3-9 Combined Assignment Operators

| Operator | Example Usage | Equivalent To |
| :--- | :--- | :--- |
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

As you can see, the combined assignment operators do not require the programmer to type the variable name twice.

Program 3-11 uses both a multiple assignment statement and a combined assignment operator.

### Program 3-11

```cpp
// This program tracks the inventory of two widget stores.
// It illustrates the use of multiple and combined assignment.
#include <iostream>
using namespace std;

int main()
{
   int begInv,   // Beginning inventory for both stores
       sold,     // Number of widgets sold
       store1,   // Store 1's inventory
       store2;   // Store 2's inventory

   // Get the beginning inventory for the two stores
   cout << "One week ago, 2 new widget stores opened\n";
   cout << "at the same time with the same beginning\n";
   cout << "inventory. What was the beginning inventory? ";
   cin >> begInv;

   // Set each store's inventory
   store1 = store2 = begInv;

   // Get the number of widgets sold at each store
   cout << "How many widgets has store 1 sold? ";
   cin >> sold;
   store1 -= sold;   // Adjust store 1's inventory

   cout << "How many widgets has store 2 sold? ";
   cin >> sold;
   store2 -= sold;   // Adjust store 2's inventory

   // Display each store's current inventory
   cout << "\nThe current inventory of each store:\n";
   cout << "Store 1: " << store1 << endl;
   cout << "Store 2: " << store2 << endl;
   return 0;
}
```

### Program Output with Example Input Shown in Bold
One week ago, 2 new widget stores opened
at the same time with the same beginning
inventory. What was the beginning inventory? 100[Enter]
How many widgets has store 1 sold? 25[Enter]
How many widgets has store 2 sold? 15[Enter]
The current inventory of each store:
Store 1: 75
Store 2: 85

More elaborate statements may be expressed with the combined assignment operators. Here is an example:
result *= a + 5;
In this statement, result is multiplied by the sum of a + 5. Notice that the precedence
of the combined assignment operators is lower than that of the regular arithmetic
operators, so the above statement is equivalent to
result = result * (a + 5);

### Table 3-10 Examples Using Combined Assignment Operators and Arithmetic Operators

| Example Usage | Equivalent to |
| :--- | :--- |
| x += b + 5; | x = x + (b + 5); |
| y -= a * 2; | y = y - (a * 2); |
| z *= 10 - c; | z = z * (10 - c); |
| a /= b + c; | a = a / (b + c); |
| c %= d - 3; | c = c % (d - 3); |

## Checkpoint

### 3.19 Write a multiple assignment statement that assigns 0 to the variables total1, subtotal, tax, and shipping.

### 3.20 Write statements using combined assignment operators to perform the following:

- A) Add 6 to x.
- B) Subtract 4 from amount.
- C) Multiply y by 4.
- D) Divide total1 by 27.
- E) Store in x the remainder of x divided by 7.
- F) Add y * 5 to x.
- G) Subtract discount times 4 from total1.
- H) Multiply increase by salesRep times 5.
- I) Divide profit by shares minus 1000.

### 3.21 What will the following program segment display?

```cpp
int unis, duo, tres;
unis = duo = tres = 5;
unis += 4;
duo *= 2;
tres -= 4;
unis /= 3;
duo += tres;
cout << unis << endl << duo << endl << tres << endl;
```

## 3.7 Formatting Output

**CONCEPT:** cout provides ways to format data as it is being displayed. This affects the way data appears on the screen.

The same data can be printed or displayed in several different ways. For example, all of the following numbers have the same value, although they look different:

- 720
- 720.0
- 720.00000000
- 7.2e+2
- +720.0

The way a value is printed is called its formatting. The cout object has a standard way of formatting variables of each data type. Sometimes, however, you need more control over the way data is displayed. Consider Program 3-12, for example, which displays three rows of numbers with spaces between each one.

### Program 3-12

```cpp
// This program displays three rows of numbers.
#include <iostream>

using namespace std;

int main()
{
   int num1 = 2897, num2 = 5,      num3 = 837,
       num4 = 34,   num5 = 7,      num6 = 1623,
       num7 = 390, num8 = 3456, num9 = 12;

   // Display the first row of numbers
   cout << num1 << " " << num2 << " " << num3 << endl;

   // Display the second row of numbers
   cout << num4 << " " << num5 << " " << num6 << endl;

   // Display the third row of numbers
   cout << num7 << " " << num8 << " " << num9 << endl;

   return 0;
}
```

### Program Output

```
2897 5 837
34 7 1623
390 3456 12
```
