
Here is a sample run:

```
Enter three points for a triangle: 1.5 -3.4 4.6 5 9.5 -3.4 [Enter]
The area of the triangle is 33.6
```

- 2.20 (Slope of a line) Write a program that prompts the user to enter the coordinates of two points (x1, y1) and (x2, y2), and displays the slope of the line that connects the two points. The formula for the slope is (y2 − y1)/(x2 − x1). Here is a sample run:

```
Enter the coordinates for two points: 4.5 -5.5 6.6 -6.5 [Enter]
The slope for the line that connects two points (4.5, -5.5) and (6.6, -6.5) is -0.47619
```

- 2.21 (Cost of driving) Write a program that prompts the user to enter the distance to drive, the fuel efficiency of the car in miles per gallon, and the price per gallon, and displays the cost of the trip. Here is a sample run:

```
Enter the driving distance: 900.5 [Enter]
Enter miles per gallon: 25.5 [Enter]
Enter price per gallon: 3.55 [Enter]
The cost of driving: $125.36
```

## Sections 2.13–2.16

- 2.22 (Financial application: calculate interest) If you know the balance and the annual percentage interest rate, you can compute the interest on the next monthly payment using the following formula:

```
interest = balance x (annualInterestRate/1200)
```

Write a program that reads the balance and the annual percentage interest rate and displays the interest for the next month. Here is a sample run:

```
Enter balance and interest rate (e.g., 3 for 3%): 1000 3.5 [Enter]
The interest is 2.91667
```

- 2.23 (Financial application: future investment value) Write a program that reads in investment amount, annual interest rate, and number of years, and displays the future investment value using the following formula:

```
futureInvestmentValue = investmentAmount x (1 + monthlyInterestRate)^(numberOfYears*12)
```

For example, if you enter amount 1000, annual interest rate 3.25%, and number of years 1, the future investment value is 1032.98. Here is a sample run:

```
Enter investment amount: 1000 [Enter]
Enter annual interest rate in percentage: 4.25 [Enter]
Enter number of years: 1 [Enter]
Accumulated value is $1043.34
```

- 2.24 (Financial application: monetary units) Rewrite Listing 2.12, ComputeChange.cpp, to fix the possible loss of accuracy when converting a float value to an int value. Enter the input as an integer whose last two digits represent the cents. For example, the input 1156 represents 11 dollars and 56 cents.

## SELECTIONS

## Objectives

- To declare `bool` variables and write Boolean expressions using relational operators (§3.2).
- To implement selection control using one-way `if` statements (§3.3).
- To implement selection control using two-way `if` statements (§3.4).
- To implement selection control using nested `if` and multi-way `if-else` statements (§3.5).
- To avoid common errors and pitfalls in `if` statements (§3.6).
- To program using selection statements for a variety of examples (BMI, ComputeTax, SubtractionQuiz) (§§3.7–3.9).
- To generate random numbers using the `rand` function and set a seed using the `srand` function (§3.9).
- To combine conditions using logical operators (`&&`, `||`, and `!`) (§3.10).
- To program using selection statements with combined conditions (LeapYear, Lottery) (§§3.11–3.12).
- To implement selection control using `switch` statements (§3.13).
- To write expressions using the conditional expressions (§3.14).
- To examine the rules governing operator precedence and operator associativity (§3.15).
- To debug errors (§3.16).

## 3.1 Introduction

The program can decide which statements to execute based on a condition.

If you enter a negative value for radius in Listing 2.2, ComputeAreaWithConsoleInput.cpp, the program displays an invalid result. If the radius is negative, you don't want the program to compute the area. How do you deal with this situation?

Like all high-level programming languages, C++ provides selection statements: statements that let you choose actions with alternative courses. You can use the following selection statement to replace lines 12–15 in Listing 2.2:

```
if (radius < 0)
{
    cout << "Incorrect input" << endl;
}
else
{
    area = radius * radius * PI;
    cout << "The area for the circle of radius " << radius
        << " is " << area << endl;
}
```

Selection statements use conditions that are Boolean expressions. A Boolean expression is an expression that evaluates to a Boolean value: true or false. We now introduce Boolean types and relational operators.

## 3.2 The bool Data Type

The bool data type declares a variable with the value either true or false.

How do you compare two values, such as whether a radius is greater than 0, equal to 0, or less than 0? C++ provides six relational operators, shown in Table 3.1, which can be used to compare two values (assume radius is 5 in the table).

| Operator | Mathematics Symbol | Name | Example (radius is 5) | Result |
| :--- | :--- | :--- | :--- | :--- |
| < | < | less than | radius < 0 | false |
| <= | <= | less than or equal to | radius <= 0 | false |
| > | > | greater than | radius > 0 | true |
| >= | >= | greater than or equal to | radius >= 0 | true |
| == | == | equal to | radius == 0 | false |
| != | != | not equal to | radius != 0 | true |

> Caution The equality testing operator is two equal signs (==), not a single equal sign (=). The latter symbol is used for assignment.

The result of the comparison is a Boolean value: true or false. A variable that holds a Boolean value is known as a Boolean variable. The bool data type is used to declare Boolean variables. For example, the following statement assigns true to the variable lightsOn:

```
bool lightsOn = true;
```

true and false are Boolean literals, just like a number such as 10. They are keywords and cannot be used as identifiers in your program. Internally, C++ uses 1 to represent true and 0 for false. If you display a bool value to the console, it is displayed as 1 if its value is true and 0 if it is false. For example,

```
cout << (4 < 5);
```

displays 1, because 4 < 5 is true.

```
cout << (4 > 5);
```

displays 0, because 4 > 5 is false.

Note In C++, you can assign a numeric value to a bool variable. Any nonzero value evaluates to true and zero value evaluates to false. For example, after the following assignment statements, b1 and b3 become true, and b2 becomes false.

```
bool b1 = -1.5; // Same as bool b1 = true
bool b2 = 0; // Same as bool b2 = false
bool b3 = 1.5; // Same as bool b3 = true
```

- 3.1 List six relational operators.

- 3.2 Assuming that x is 1, show the result of the following Boolean expressions:
  - (x > 0)
  - (x < 0)
  - (x == 0)
  - (x != 0)
  - (x >= 1)
  - (x <= 1)

- 3.3 Show the printout of the following code:

```
bool b = true;
int i = b;
cout << b << endl;
cout << i << endl;
```

## 3.3 if Statements

An if statement is a construct that enables a program to specify alternative path of execution.

The programs that you have written so far execute in sequence. However, often there are situations in which you must provide alternative paths. C++ provides several types of selection statements: one-way if statements, two-way if-else statements, nested if statements, switch statements, and conditional expressions.

A one-way if statement executes an action if and only if the condition is true. The syntax for a one-way if statement is shown here:

```
if (boolean-expression)
{
 statement(s);
}
```

The flowchart in Figure 3.1a illustrates how C++ executes the syntax of an if statement. A flowchart is a diagram that describes an algorithm or process, showing the steps as boxes of various kinds, and their order by connecting them with arrows. Process operations are represented in these boxes, and arrows connecting them represent flow of control. A diamond box is used to denote a Boolean condition and a rectangle box is used to represent statements.

![](img/ee1edca5e149dc7b6a059a942086b278_98_0.png)

Figure 3.1 An if statement executes statements if the boolean-expression evaluates to true.

If the boolean-expression evaluates to true, the statements in the block are executed. As an example, see the following code:

```
if (radius >= 0)
{
    area = radius * radius * PI;
    cout << "The area for the circle of " <<
        "radius " << radius << " is " << area;
}
```

The flowchart of the preceding statement is shown in Figure 3.1b. If the value of radius is greater than or equal to 0, then the area is computed and the result is displayed; otherwise, the two statements in the block will not be executed.

The boolean-expression is enclosed in parentheses. For example, the code in (a) below is wrong. The corrected version is shown in (b).

![](img/ee1edca5e149dc7b6a059a942086b278_98_1.png)
