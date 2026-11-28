
These steps could be diagrammed in the following way:

```
outcome = 12 + 6 / 3
outcome = 12 + 2
outcome = 14
```

Table 3-1 shows the precedence of the arithmetic operators. The operators at the top of the table have higher precedence than the ones below them.

## Table 3-1 Precedence of Arithmetic Operators (Highest to Lowest)

| | | |
|---|---|---|
| ( ) | | Expressions within parentheses are evaluated first |
| - | unary | Negation of a value, e.g., -6 |
| * / % | binary | Multiplication, division, and modulus |
| + - | binary | Addition and subtraction |

The multiplication, division, and modulus operators have the same precedence. This is also true of the addition and subtraction operators. Table 3-2 shows some expressions with their values.

## Table 3-2 Some Expressions

| Expression | Value |
|---|---|
| 5 + 2 * 4 | 13 |
| 10 / 2 - 3 | 2 |
| 8 + 12 * 2 - 4 | 28 |
| 4 + 17 % 2 - 1 | 4 |
| 6 - 3 * 2 + 7 - 1 | 6 |

## Associativity

Associativity is the order in which an operator works with its operands. Associativity is either left to right or right to left. The associativity of the division operator is left to right, so it divides the operand on its left by the operand on its right. Table 3-3 shows the arithmetic operators and their associativity.

## Table 3-3 Associativity of Arithmetic Operators

| Operator | Associativity |
|---|---|
| (unary negation) - | Right to left |
| * / % | Left to right |
| + - | Left to right |

## Grouping with Parentheses

Parts of a mathematical expression may be grouped with parentheses to force some operations to be performed before others. When a pair of parentheses is encountered, the expression inside the parentheses is evaluated before any expressions outside of it. Thus, in the following statement, a plus b is evaluated first. Then its sum is divided by 4.

```
average = (a + b) / 4;
```

Without the parentheses b would be divided by 4 before adding a to the result because the division operator has a higher precedence than the addition operator. Table 3-4 shows more expressions and their values.

| Expression | Value |
| :--- | :--- |
| (5 + 2) * 4 | 28 |
| 10 / (5 - 3) | 5 |
| 8 + 12 * (6 - 2) | 56 |
| (4 + 17) % 2 - 1 | 0 |
| (6 - 3) * (2 + 7) / 3 | 9 |

## Converting Algebraic Expressions to Programming Statements

In algebra it is not always necessary to use an operator for multiplication. C++, however, requires an operator for any mathematical operation. Table 3-5 shows some algebraic expressions that perform multiplication and the equivalent C++ expressions.

| Algebraic Expression | Operation | C++ Equivalent |
| :--- | :--- | :--- |
| 6B | 6 times B | 6 * B |
| (3)(12) | 3 times 12 | 3 * 12 |
| 4xy | 4 times x times y | 4 * x * y |

When converting some algebraic expressions to C++, you may have to insert parentheses that do not appear in the algebraic expression. For example, look at the following expression:

x = \frac{a + b}{c}

To convert this to a C++ statement, a + b will have to be enclosed in parentheses:

```
x = (a + b) / c;
```

Table 3-6 shows more algebraic expressions and their C++ equivalents.

## Table 3-6 Algebraic and C++ Expressions

| Algebraic Expression | C++ Expression |
| :--- | :--- |
| y = 3/2 | y = x / 2 * 3; |
| z = 3bc + 4 | z = 3 * b * c + 4; |
| a = (3x + 2) / 4a - 1 | a = (3 * x + 2) / (4 * a - 1) |

## No Exponents Please!

Unlike many programming languages, C++ does not have an exponent operator. Raising a number to a power requires the use of a library function. The C++ library isn't a place where you check out books, but a collection of specialized functions. Think of a library function as a "routine" that performs a specific operation. One of the library functions is called pow, and its purpose is to raise a number to a power. Here is an example of how it's used:

```
area = pow(4.0, 2);
```

This statement contains a call to the pow function. The numbers inside the parentheses are arguments. Arguments are information being sent to the function. The pow function always raises the first argument to the power of the second argument. In this example, 4.0 is raised to the power of 2. The result is returned from the function and used in the statement where the function call appears. The pow function expects floating-point arguments. On some C++ compilers integer arguments will also work, but since many compilers require that at least the first argument be a double, that is the convention we use in this book. The value returned from the function is always a double number. In this case, 16.0 is returned from pow and assigned to the variable area. This is illustrated in Figure 3-3.

## Figure 3-3

![](img/9245f44394d422ccff065269d9e9978e_114_0.png)

The statement area = pow(4.0, 2) is equivalent to the following algebraic statement:

```
area = 4^2
```

Here is another example of a statement using the pow function. It assigns 3 times 6^3 to x:

```
x = 3 * pow(6.0, 3);
```

And the following statement displays the value of 5 raised to the power of 4:

```
cout << pow(5.0, 4);
```

It might be helpful to think of pow as a "black box" that accepts two numbers and then sends a third number out. The number that comes out has the value of the first number raised to the power of the second number, as illustrated in Figure 3-4.

## Figure 3-4

![](img/9245f44394d422ccff065269d9e9978e_115_0.png)

There are some guidelines that should be followed when the pow function is used. First, the program must include the cmath header file. Second, at least the first of the two arguments you pass to the function, if not both, should be a double. Third, because the pow function returns a double value, any variable that value is assigned to should also be a double. For example, in the following statement the variable area should be defined as a double.

```
area = pow(4.0, 2);
```

Program 3-6 solves a simple algebraic problem. It asks the user to enter the radius of a circle and then calculates the area of the circle. The formula is

Area = πr²

which is expressed in the program as

```
area = 3.14159 * pow(radius, 2);
```

## Program 3-6

```
1 // This program calculates the area of a circle. The formula for the
2 // area of a circle is PI times the radius squared. PI is 3.14159.
3 #include <iostream>
4 #include <cmath> // Needed for the pow function
5 using namespace std;
6
7 int main()
8 {
9 double area, radius;
10
11 cout << "This program calculates the area of a circle.\n";
12
13 // Get the radius
14 cout << "What is the radius of the circle? ";
15 cin >> radius;
16
17 // Compute and display the area
18 area = 3.14159 * pow(radius, 2);
19 cout << "The area is " << area << endl;
20 return 0;
21 }
```

> Program Output with Example Input Shown in Bold
> This program calculates the area of a circle.
> What is the radius of the circle? 10[Enter]
> The area is 314.159

NOTE: Program 3-6 is presented as a demonstration of the pow function. In reality, there is no reason to use this function in such a simple operation. Line 18 could just as easily be written
area = 3.14159 * radius * radius;
The pow function is useful, however, in operations that involve larger exponents.

## Checkpoint

- 3.9 In each of the following cases, tell which operator has higher precedence or whether they have the same precedence.
  - A) + and *
  - B) * and /
  - C) / and %

- 3.10 Complete the following table by writing the value of each expression in the Value column.

| Expression | Value |
| :--- | :--- |
| 6 + 3 * 5 | |
| 12 / 2 - 4 | |
| 9 + 14 / 2 - 6 | |
| 5 + 19 % 3 - 1 | |
| (6 + 2) * 3 | |
| 14 / (11 - 4) | |
| 9 + 12 * (8 - 3) | |
| (6 + 17) % 2 - 1 | |
| (9 - 3) * (6 / 9) / 3 | |

- 3.11 Write C++ expressions for the following algebraic expressions:
  - y = 6x
  - a = 2b + 4c
  - y = x^3
  - g = (x + 2) / z^2
  - y = x^2 / z^2

- 3.12 Study the following program code and then complete the table following it.

```
double value1, value2, value3;
cout << "Enter a number: ";
cin >> value1;
value2 = 2 * pow(value1, 2);
value3 = 3 * value2 / 2 - 1;
cout << value3;
```
