
It could be diagrammed in the following way:

```
outcome = 12 + 6 / 3
       \ /
outcome = 12 + 2
outcome = 14
```

## Table 3-1 Precedence of Arithmetic Operators (Highest to Lowest)

| Operator |
| --- |
| (unary negation) – |
| * / % |
| + – |

The multiplication, division, and modulus operators have the same precedence. This is also true of the addition and subtraction operators. Table 3-2 shows some expressions with their values.

## Table 3-2 Some Simple Expressions and Their Values

| Expression | Value |
| --- | --- |
| 5 + 2 * 4 | 13 |
| 10 / 2 - 3 | 2 |
| 8 + 12 * 2 - 4 | 28 |
| 4 + 17 % 2 - 1 | 4 |
| 6 - 3 * 2 + 7 - 1 | 6 |

## Associativity

An operator's associativity is either left to right, or right to left. If two operators sharing an operand have the same precedence, they work according to their associativity. Table 3-3 lists the associativity of the arithmetic operators. As an example, look at the following expression:

```
5 - 3 + 2
```

Both the – and + operators in this expression have the same precedence, and they have left to right associativity. So, the operators will work from left to right. This expression is the same as:

```
((5 – 3) + 2)
```

Here is another example:

```
12 / 6 * 4
```

Because the / and * operators have the same precedence, and they have left to right associativity, they will work from left to right. This expression is the same as:

```
((12 / 6) * 4)
```

## Table 3-3 Associativity of Arithmetic Operators

| Operator | Associativity |
| --- | --- |
| (unary negation) - | Right to left |
| * / % | Left to right |
| + - | Left to right |

## Grouping with Parentheses

Parts of a mathematical expression may be grouped with parentheses to force some operations to be performed before others. In the following statement, the sum of `a + b` is divided by 4.

```
result = (a + b) / 4;
```

Without the parentheses, however, `b` would be divided by 4 and the result added to `a`. Table 3-4 shows more expressions and their values.

## Table 3-4 More Simple Expressions and Their Values

| Expression | Value |
| --- | --- |
| (5 + 2) * 4 | 28 |
| 10 / (5 - 3) | 5 |
| 8 + 12 * (6 - 2) | 56 |
| (4 + 17) % 2 - 1 | 0 |
| (6 - 3) * (2 + 7) / 3 | 9 |

## Converting Algebraic Expressions to Programming Statements

In algebra it is not always necessary to use an operator for multiplication. C++, however, requires an operator for any mathematical operation. Table 3-5 shows some algebraic expressions that perform multiplication and the equivalent C++ expressions.

## Table 3-5 Algebraic and C++ Multiplication Expressions

| Algebraic Expression | Operation | C++ Equivalent |
| --- | --- | --- |
| 6B | 6 times B | 6 * B |
| (3)(12) | 3 times 12 | 3 * 12 |
| 4xy | 4 times x times y | 4 * x * y |

When converting some algebraic expressions to C++, you may have to insert parentheses that do not appear in the algebraic expression. For example, look at the following expression:

$x = \frac{a + b}{c}$

To convert this to a C++ statement, `a + b` will have to be enclosed in parentheses:

```
x = (a + b) / c;
```

Table 3-6 shows more algebraic expressions and their C++ equivalents.

| Algebraic Expression | C++ Expression |
| --- | --- |
| \( y = 3\frac{x}{2} \) | `y = x / 2 * 3;` |
| \( z = 3bc + 4 \) | `z = 3 * b * c + 4;` |
| \( a = \frac{3x+2}{4a-1} \) | `a = (3 * x + 2) / (4 * a - 1)` |

## No Exponents Please!

Unlike many programming languages, C++ does not have an exponent operator. Raising a number to a power requires the use of a library function. The C++ library isn’t a place where you check out books, but a collection of specialized functions. Think of a library function as a “routine” that performs a specific operation. One of the library functions is called pow, and its purpose is to raise a number to a power. Here is an example of how it’s used:

```
area = pow(4.0, 2.0);
```

This statement contains a call to the pow function. The numbers inside the parentheses are arguments. Arguments are data being sent to the function. The pow function always raises the first argument to the power of the second argument. In this example, 4 is raised to the power of 2. The result is returned from the function and used in the statement where the function call appears. In this case, the value 16 is returned from pow and assigned to the variable area. This is illustrated in Figure 3-3.

## Figure 3-3

![](img/cb50af9c16179642c9b2f83307a76847_122_0.png)

The statement area = pow(4.0, 2.0) is equivalent to the following algebraic statement: area = 4²

Here is another example of a statement using the pow function. It assigns 3 times 6³ to x:

```
x = 3 * pow(6.0, 3.0);
```

And the following statement displays the value of 5 raised to the power of 4:

```
cout << pow(5.0, 4.0);
```

It might be helpful to think of pow as a “black box” that you plug two numbers into, and that then sends a third number out. The number that comes out has the value of the first number raised to the power of the second number, as illustrated in Figure 3-4:

## Figure 3-4

![](img/cb50af9c16179642c9b2f83307a76847_123_0.png)

There are some guidelines that should be followed when the pow function is used. First, the program must include the cmath header file. Second, the arguments that you pass to the pow function should be doubles. Third, the variable used to store pow’s return value should be defined as a double. For example, in the following statement the variable area should be a double:

```
area = pow(4.0, 2.0);
```

Program 3-5 solves a simple algebraic problem. It asks the user to enter the radius of a circle and then calculates the area of the circle. The formula is

Area = πr²

which is expressed in the program as

```
area = PI * pow(radius, 2.0);
```

## Program 3-5

```
// This program calculates the area of a circle.
// The formula for the area of a circle is Pi times
// the radius squared. Pi is 3.14159.
#include <iostream>
#include <cmath> // needed for pow function
using namespace std;

int main()
{
    const double PI = 3.14159;
    double area, radius;

    cout << "This program calculates the area of a circle.\n";
    cout << "What is the radius of the circle? ";
    cin >> radius;
    area = PI * pow(radius, 2.0);
    cout << "The area is " << area << endl;
    return 0;
}
```

## Program Output with Example Input Shown in Bold

This program calculates the area of a circle.
What is the radius of the circle? **10 [Enter]**
The area is 314.159

NOTE: Program 3-5 is presented as a demonstration of the pow function. In reality, there is no reason to use the pow function in such a simple operation. The math statement could just as easily be written as

area = PI * radius * radius;

The pow function is useful, however, in operations that involve larger exponents.

![](img/cb50af9c16179642c9b2f83307a76847_124_0.png)

## In the Spotlight:

### Calculating an Average

Determining the average of a group of values is a simple calculation: You add all of the values and then divide the sum by the number of values. Although this is a straightforward calculation, it is easy to make a mistake when writing a program that calculates an average. For example, let's assume that a, b, and c are double variables. Each of the variables holds a value and we want to calculate the average of those values. If we are careless, we might write a statement such as the following to perform the calculation:

```
average = a + b + c / 3.0;
```

Can you see the error in this statement? When it executes, the division will take place first. The value in c will be divided by 3.0, and then the result will be added to the sum of a + b. That is not the correct way to calculate an average. To correct this error we need to put parentheses around a + b + c, as shown here:

```
average = (a + b + c) / 3.0;
```

Let's step through the process of writing a program that calculates an average. Suppose you have taken three tests in your computer science class, and you want to write a program that will display the average of the test scores. Here is the algorithm in pseudocode:

- Get the first test score.
- Get the second test score.
- Get the third test score.
- Calculate the average by adding the three test scores and dividing the sum by 3.
- Display the average.

In the first three steps we prompt the user to enter three test scores. Let's say we store those test scores in the double variables test1, test2, and test3. Then in the fourth step we calculate the average of the three test scores. We will use the following statement to perform the calculation and store the result in the average variable, which is a double:

```
average = (test1 + test2 + test3) / 3.0;
```

The last step is to display the average. Program 3-6 shows the program.
