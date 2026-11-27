
You may also assign values to variables as part of the definition. This is called initialization. Program 2-19 shows how it is done.

## Program 2-19

```cpp
// This program shows variable initialization.
#include <iostream>
using namespace std;

int main()
{
   int month = 2, days = 28;

   cout << "Month " << month << " has " << days << " days.\n";
   return 0;
}
```

## Program Output

Month 2 has 28 days.

As you can see, this simplifies the program and reduces the number of statements that must be typed by the programmer. Here are examples of other definition statements that perform initialization.

```cpp
double interestRate = 12.9;
char stockcode = 'D';
long customerNum = 459L;
```

Of course, there are always variations on a theme. C++ allows you to define several variables and only initialize some of them. Here is an example of such a definition:

```cpp
int flightNum = 89, travelTime, departure = 10, distance;
```

The variable flightNum is initialized to 89 and departure is initialized to 10. The variables travelTime and distance remain uninitialized.

## 2.13 Scope

> CONCEPT: A variable's scope is the part of the program that has access to the variable.

Every variable has a scope. The scope of a variable is the part of the program where the variable may be used. The rules that define a variable's scope are complex, and you will only be introduced to the concept here. In other sections of the book we will revisit this topic and expand on it.

The first rule of scope you should learn is that a variable cannot be used in any part of the program before the definition. Program 2-20 illustrates this.

## Program 2-20

```cpp
1 // This program can't find its variable.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     cout << value; // ERROR! value not defined yet!
8
9     int value = 100;
10
11    return 0;
12 }
```

The program will not work because line 7 attempts to send the contents of the variable value to cout before the variable is defined. The compiler reads your program from top to bottom. If it encounters a statement that uses a variable before the variable is defined, an error will result. To correct the program, the variable definition must be put before any statement that uses it.

## 2.14 Arithmetic Operators

CONCEPT: There are many operators for manipulating numeric values and performing arithmetic operations.

C++ offers a multitude of operators for manipulating data. Generally, there are three types of operators: unary, binary, and ternary. These terms reflect the number of operands an operator requires.

VideoNote
Assignment Statements and
Simple Math
Expressions

Unary operators only require a single operand. For example, consider the following expression:

```cpp
-5
```

Of course, we understand this represents the value negative five. The literal 5 is preceded by the minus sign. The minus sign, when used this way, is called the negation operator. Since it only requires one operand, it is a unary operator.

Binary operators work with two operands. The assignment operator is in this category. Ternary operators, as you may have guessed, require three operands. C++ only has one ternary operator, which will be discussed in Chapter 4.

Arithmetic operations are very common in programming. Table 2-9 shows the common arithmetic operators in C++.

## Table 2-9 Fundamental Arithmetic Operators

| Operator | Meaning | Type | Example |
|---|---|---|---|
| + | Addition | Binary | `total = cost + tax;` |
| - | Subtraction | Binary | `cost = total - tax;` |
| * | Multiplication | Binary | `tax = cost * rate;` |
| / | Division | Binary | `salePrice = original / 2;` |
| % | Modulus | Binary | `remainder = value % 3;` |

Each of these operators works as you probably expect. The addition operator returns the sum of its two operands. In the following assignment statement, the variable amount will be assigned the value 12:

```cpp
amount = 4 + 8;
```

The subtraction operator returns the value of its right operand subtracted from its left operand. This statement will assign the value 98 to temperature:

```cpp
temperature = 112 - 14;
```

The multiplication operator returns the product of its two operands. In the following statement, markup is assigned the value 3:

```cpp
markup = 12 * 0.25;
```

The division operator returns the quotient of its left operand divided by its right operand. In the next statement, points is assigned the value 5:

```cpp
points = 100 / 20;
```

It is important to note that when both of the division operator’s operands are integers, the result of the division will also be an integer. If the result has a fractional part, it will be thrown away. We will discuss this behavior, which is known as integer division, in greater detail later in this section.

The modulus operator, which only works with integer operands, returns the remainder of an integer division. The following statement assigns 2 to leftover:

```cpp
leftover = 17 % 3;
```

In Chapter 3 you will learn how to use these operators in more complex mathematical formulas. For now we will concentrate on their basic usage. For example, suppose we need to write a program that calculates and displays an employee’s total wages for the week. The regular hours for the work week are 40, and any hours worked over 40 are considered overtime. The employee earns $18.25 per hour for regular hours, and $27.78 per hour for overtime hours. The employee has worked 50 hours this week. The following pseudocode algorithm shows the program's logic.

```
Regular wages = base pay rate × regular hours
Overtime wages = overtime pay rate × overtime hours
Total wages = regular wages + overtime wages
Display the total wages
```

Program 2-21 shows the C++ code for the program.

## Program 2-21

```cpp
// This program calculates hourly wages, including overtime.
#include <iostream>
using namespace std;
int main()
{
   double regularWages,       // To hold regular wages
          basePayRate = 18.25,   // Base pay rate
          regularHours = 40.0,   // Hours worked less overtime
          overtimeWages,         // To hold overtime wages
          overtimePayRate = 27.78, // Overtime pay rate
          overtimeHours = 10,    // Overtime hours worked
          totalWages;            // To hold total wages

   // Calculate the regular wages.
   regularWages = basePayRate * regularHours;

   // Calculate the overtime wages.
   overtimeWages = overtimePayRate * overtimeHours;

   // Calculate the total wages.
   totalWages = regularWages + overtimeWages;

   // Display the total wages.
   cout << "Wages for this week are $" << totalWages << endl;
   return 0;
}
```

## Program Output

Wages for this week are $1007.8

Let's take a closer look at the program. As mentioned in the comments, there are variables for regular wages, base pay rate, regular hours worked, overtime wages, overtime pay rate, overtime hours worked, and total wages.

Here is line 16, which multiplies basePayRate times regularHours and stores the result in regularWages:

```cpp
regularWages = basePayRate * regularHours;
```

Here is line 19, which multiplies overtimePayRate times overtimeHours and stores the result in overtimeWages:

```cpp
overtimeWages = overtimePayRate * overtimeHours;
```

Line 22 adds the regular wages and the overtime wages and stores the result in totalWages:

```cpp
totalWages = regularWages + overtimeWages;
```

Line 25 displays the message on the screen reporting the week's wages.

## Integer Division

When both operands of a division statement are integers, the statement will result in _integer division_. This means the result of the division will be an integer as well. If there is a remainder, it will be discarded. For example, look at the following code:

```cpp
double number;
number = 5 / 2;
```

This code divides 5 by 2 and assigns the result to the `number` variable. What will be stored in `number`? You would probably assume that 2.5 would be stored in `number` because that is the result your calculator shows when you divide 5 by 2. However, that is not what happens when the previous C++ code is executed. Because the numbers 5 and 2 are both integers, the fractional part of the result will be thrown away, or truncated. As a result, the value 2 will be assigned to the `number` variable.

In the previous code, it doesn't matter that the `number` variable is declared as a `double` because the fractional part of the result is discarded before the assignment takes place. In order for a division operation to return a floating-point value, one of the operands must be of a floating-point data type. For example, the previous code could be written as follows:

```cpp
double number;
number = 5.0 / 2;
```

In this code, 5.0 is treated as a floating-point number, so the division operation will return a floating-point number. The result of the division is 2.5.

## In the Spotlight:

### Calculating Percentages and Discounts

Determining percentages is a common calculation in computer programming. Although the % symbol is used in general mathematics to indicate a percentage, most programming languages (including C++) do not use the % symbol for this purpose. In a program, you have to convert a percentage to a floating-point number, just as you would if you were using a calculator. For example, 50 percent would be written as 0.5 and 2 percent would be written as 0.02.

Let's look at an example. Suppose you earn $6,000 per month and you are allowed to contribute a portion of your gross monthly pay to a retirement plan. You want to determine the amount of your pay that will go into the plan if you contribute 5 percent, 7 percent, or 10 percent of your gross wages. To make this determination you write the program shown in Program 2-22.

## Program 2-22

```cpp
1 // This program calculates the amount of pay that
2 // will be contributed to a retirement plan if 5%,
3 // 7%, or 10% of monthly pay is withheld.
4 #include <iostream>
5 using namespace std;
6
```
