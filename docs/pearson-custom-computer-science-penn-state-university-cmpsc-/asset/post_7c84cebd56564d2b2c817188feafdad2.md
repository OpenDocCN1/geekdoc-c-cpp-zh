
Unary operators only require a single operand. For example, consider the following expression: -5

Of course, we understand this represents the value negative five. The literal 5 is preceded by the minus sign. The minus sign, when used this way, is called the negation operator. Since it only requires one operand, it is a unary operator.

Binary operators work with two operands. The assignment operator is in this category. Ternary operators, as you may have guessed, require three operands. C++ only has one ternary operator.

Arithmetic operations are very common in programming. Table 9 shows the common arithmetic operators in C++.

| Operator | Meaning | Type | Example |
| :--- | :--- | :--- | :--- |
| + | Addition | Binary | total = cost + tax; |
| - | Subtraction | Binary | cost = total - tax; |
| * | Multiplication | Binary | tax = cost * rate; |
| / | Division | Binary | salePrice = original / 2; |
| % | Modulus | Binary | remainder = value % 3; |

Each of these operators works as you probably expect. The addition operator returns the sum of its two operands. In the following assignment statement, the variable amount will be assigned the value 12:
amount = 4 + 8;

The subtraction operator returns the value of its right operand subtracted from its left operand. This statement will assign the value 98 to temperature:
temperature = 112 - 14;

The multiplication operator returns the product of its two operands. In the following statement, markup is assigned the value 3:
markup = 12 * 0.25;

The division operator returns the quotient of its left operand divided by its right operand. In the next statement, points is assigned the value 5:
points = 100 / 20;

It is important to note that when both of the division operator's operands are integers, the result of the division will also be an integer. If the result has a fractional part, it will be thrown away. We will discuss this behavior, which is known as integer division, in greater detail later in this section.

The modulus operator, which only works with integer operands, returns the remainder of an integer division. The following statement assigns 2 to leftOver:
leftOver = 17 % 3;

These operators can be used in more complex mathematical formulas. For now we will concentrate on their basic usage. For example, suppose we need to write a program that calculates and displays an employee's total wages for the week. The regular hours for the work week are 40, and any hours worked over 40 are considered overtime. The employee earns $18.25 per hour for regular hours and $27.78 per hour for overtime hours. The employee has worked 50 hours this week. The following pseudocode algorithm shows the program's logic.

```
Regular wages = base pay rate x regular hours
Overtime wages = overtime pay rate x overtime hours
Total wages = regular wages + overtime wages
Display the total wages
```

Program 21 shows the C++ code for the program.

## Program 21

```
// This program calculates hourly wages, including overtime.
#include <iostream>
using namespace std;

int main()
{
   double regularWages,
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

```
Wages for this week are $1007.8
```

Let's take a closer look at the program. As mentioned in the comments, there are variables for regular wages, base pay rate, regular hours worked, overtime wages, overtime pay rate, overtime hours worked, and total wages.

Here is line 16, which multiplies basePayRate times regularHours and stores the result in regularWages:

```
regularWages = basePayRate * regularHours;
```

Here is line 19, which multiplies overtimePayRate times overtimeHours and stores the result in overtimeWages:

```
overtimeWages = overtimePayRate * overtimeHours;
```

Line 22 adds the regular wages and the overtime wages and stores the result in totalWages:

```
totalWages = regularWages + overtimeWages;
```

Line 25 displays the message on the screen reporting the week's wages.

## Integer Division

When both operands of a division statement are integers, the statement will result in integer division. This means the result of the division will be an integer as well. If there is a remainder, it will be discarded. For example, look at the following code:

```
double number;
number = 5 / 2;
```

This code divides 5 by 2 and assigns the result to the number variable. What will be stored in number? You would probably assume that 2.5 would be stored in number because that is the result your calculator shows when you divide 5 by 2. However, that is not what happens when the previous C++ code is executed. Because the numbers 5 and 2 are both integers, the fractional part of the result will be thrown away, or truncated. As a result, the value 2 will be assigned to the number variable.

In the previous code, it doesn't matter that the number variable is declared as a double because the fractional part of the result is discarded before the assignment takes place. In order for a division operation to return a floating-point value, one of the operands must be of a floating-point data type. For example, the previous code could be written as follows:

```
double number;
number = 5.0 / 2;
```

In this code, 5.0 is treated as a floating-point number, so the division operation will return a floating-point number. The result of the division is 2.5.

## In the Spotlight: Calculating Percentages and Discounts

![](img/ea048bc65e8ee21d98a0fbb890f80641_70_0.png)

Determining percentages is a common calculation in computer programming. Although the % symbol is used in general mathematics to indicate a percentage, most programming languages (including C++) do not use the % symbol for this purpose. In a program, you have to convert a percentage to a floating-point number, just as you would if you were using a calculator. For example, 50 percent would be written as 0.5 and 2 percent would be written as 0.02.

Let's look at an example. Suppose you earn $6,000 per month and you are allowed to contribute a portion of your gross monthly pay to a retirement plan. You want to determine the amount of your pay that will go into the plan if you contribute 5 percent, 7 percent, or 10 percent of your gross wages. To make this determination you write the program shown in Program 22.

## Program 22

```
// This program calculates the amount of pay that
// will be contributed to a retirement plan if 5%,
// 7%, or 10% of monthly pay is withheld.
#include <iostream>
using namespace std;

int main()
{
   // Variables to hold the monthly pay and the
   // amount of contribution.
   double monthlyPay = 6000.0, contribution;

   // Calculate and display a 5% contribution.
   contribution = monthlyPay * 0.05;
   cout << "5 percent is $" << contribution
        << " per month.\n";

   // Calculate and display a 7% contribution.
   contribution = monthlyPay * 0.07;
   cout << "7 percent is $" << contribution
        << " per month.\n";

   // Calculate and display a 10% contribution.
   contribution = monthlyPay * 0.1;
   cout << "10 percent is $" << contribution
        << " per month.\n";
   return 0;
}
```

## Program Output

```
5 percent is $300 per month.
7 percent is $420 per month.
10 percent is $600 per month.
```

Line 11 defines two variables: monthlyPay and contribution. The monthlyPay variable, which is initialized with the value 6000.0, holds the amount of your monthly pay. The contribution variable will hold the amount of a contribution to the retirement plan.

The statements in lines 14 through 16 calculate and display 5 percent of the monthly pay. The calculation is done in line 14, where the monthlyPay variable is multiplied by 0.05. The result is assigned to the contribution variable, which is then displayed in line 15.

Similar steps are taken in Lines 18 through 21, which calculate and display 7 percent of the monthly pay, and lines 24 through 26, which calculate and display 10 percent of the monthly pay.
