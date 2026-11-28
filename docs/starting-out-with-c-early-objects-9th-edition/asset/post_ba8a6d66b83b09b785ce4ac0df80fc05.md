
## 19. Math Tutor

Write a program that can be used as a math tutor for a young student. The program should display two random numbers between 1 and 9 to be added, such as

```
  2
+1
```

After the student has entered an answer and pressed the [Enter] key, the program should display the correct answer so the student can see if his or her answer is correct.

## 20. Interest Earned

Assuming there are no deposits other than the original investment, the balance in a savings account after one year may be calculated as

```
Amount = Principal * (1 + Rate / T)^T
```

- where Principal is the balance in the account
- Rate is the annual interest rate,
- T is the number of times the interest is compounded during a year (e.g., T is 4 if the interest is compounded quarterly).

Write a program that asks for the principal, the interest rate, and the number of times the interest is compounded. It should display a report similar to the following:

Interest Rate: 4.25%
Times Compounded: 12
Principal: $ 1000.00
Interest: $ 43.33
Final balance: $ 1043.33

## 21. Monthly Payments

The monthly payment on a loan may be calculated by the following formula:

```
Payment = Rate*(1+Rate)^N / ((1+Rate)^N - 1) * L
```

- Rate is the monthly interest rate, which is the annual interest rate divided by 12. (A 12 percent annual interest would be 1 percent monthly interest.)
- N is the number of payments
- L is the amount of the loan.

Write a program that asks for these values and displays a report similar to the following:

Loan Amount: $ 10000.00
Monthly Interest Rate: 1%
Number of Payments: 36
Monthly Payment: $ 332.14
Amount Paid Back: $ 11957.15
Interest Paid: $ 1957.15

## 22. Pizza Slices

Joe's Pizza Palace needs a program to calculate the number of slices a pizza of any size can be divided into. The program should perform the following steps:

- A) Ask the user for the diameter of the pizza in inches.
- B) Divide the diameter by 2 to get the radius.
- C) Calculate the number of slices that may be taken from a pizza of that size if each slice has an area of 14.125 square inches.
- D) Display a message telling the number of slices.

The number of square inches in the total pizza can be calculated with this formula:

Area = πr²

where variable r is the radius of the pizza and π is the Greek letter PI. In your program make PI a named constant with the value 3.14. Display the number of slices as a whole number (i.e., with no decimals).

## 23. How Many Pizzas?

Modify the program you wrote in Programming Challenge 22 so that it reports the number of pizzas you need to buy for a party if each person attending is expected to eat an average of four slices. The program should ask the user for the number of people who will be at the party and for the diameter of the pizzas to be ordered. It should then calculate and display the number of pizzas to purchase. Because it is impossible to buy a part of a pizza, the number of required pizzas should be displayed as a whole number.

## 24. Angle Calculator

Write a program that asks the user for an angle, entered in radians. The program should then display the sine, cosine, and tangent of the angle. (Use the sin, cos, and tan library functions to determine these values.) The output should be displayed in fixed-point notation, rounded to four decimal places of precision.

## 25. Stock Transaction Program

Last month Joe purchased 100 shares of stock for $45.50 per share and paid his stock broker a commission that amounted to 2 percent of the total amount he paid for the stock.

Two months later Joe sold the stock for $47.92 per share and paid his stock broker another commission that amounted to 2 percent of the total amount he received for the stock.

Write a program that displays the following information:

- • The amount of money Joe paid for the stock.
- • The amount of commission Joe paid his broker when he bought the stock.
- • The amount that Joe sold the stock for.
- • The amount of commission Joe paid his broker when he sold the stock.
- • The amount of profit or loss that Joe had after selling his stock and paying both broker commissions.

## Making Decisions

### TOPICS

- 4.1 Relational Operators
- 4.2 The if Statement
- 4.3 The if/else Statement
- 4.4 The if/else if Statement
- 4.5 Menu-Driven Programs
- 4.6 Nested if Statements
- 4.7 Logical Operators
- 4.8 Validating User Input
- 4.9 More about Blocks and Scope
- 4.10 More about Characters and Strings
- 4.11 The Conditional Operator
- 4.12 The switch Statement
- 4.13 Enumerated Data Types
- 4.14 Focus on Testing and Debugging: Validating Output Results
- 4.15 Green Fields Landscaping Case Study—Part 2
- 4.16 Tying It All Together: Fortune Teller

### 4.1 Relational Operators

**CONCEPT:** Relational operators allow you to compare numeric and char values and determine whether one is greater than, less than, equal to, or not equal to another.

So far, the programs you have written follow this simple scheme:

- Gather input from the user.
- Perform one or more calculations.
- Display the results on the screen.

Computers are good at performing calculations, but they are also quite adept at comparing values to determine if one is greater than, less than, or equal to, the other. These types of operations are valuable for tasks such as examining sales figures, determining profit and loss, checking a number to ensure it is within an acceptable range, and validating the input given by a user.

Numeric data is compared in C++ by using relational operators. Characters can also be compared with these operators because characters are considered numeric values in C++. Each relational operator determines whether a specific relationship exists between two values. For example, the greater-than operator (>) determines if a value is greater than another. The equality operator (==) determines if two values are equal. Table 4-1 lists all of C++'s relational operators.

### Table 4-1 Relational Operators

| Relational Operators | Meaning |
|---|---|
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |
| == | Equal to |
| != | Not equal to |

![](img/b0fd593dc94af7459b788a558d2ae110_190_0.png)

> NOTE: All the relational operators are binary operators with left-to-right associativity. Recall that associativity is the order in which an operator works with its operands.

All of the relational operators are binary. This means they use two operands. Here is an example of an expression using the greater-than operator:

```
x > y
```

This expression is called a relational expression. It is used to determine whether x is greater than y. The following expression determines whether x is less than y:

```
x < y
```

### The Value of a Relationship

So, how are relational expressions used in a program? Remember, all expressions have a value. Relational expressions are Boolean expressions, which means their value can only be true or false. If x is greater than y, the expression x > y will be true and the expression x < y will be false.

The == operator determines whether the operand on its left is equal to the operand on its right. If both operands have the same value, the expression is true. Assuming that a is 4, the following expression is true:

```
a == 4
```

and the following expression is false:

```
a == 2
```

WARNING! Notice the equality operator is two = symbols together. Don't confuse this operator with the assignment operator, which is one = symbol. The == operator determines if a variable is equal to another value, but the = operator assigns the value on the operator's right to the variable on its left. There will be more about this later in the chapter.

Two of the relational operators actually test for a pair of relationships. The >= operator determines whether the operand on its left is greater than _or_ equal to the operand on the right. If a is 4, b is 6, and c is 4, both of the following expressions are true:

```
b >= a
a >= c
```

and the following expression is false:

```
a >= 5
```

The <= operator determines whether the operand on its left is less than _or_ equal to the operand on its right. Once again, if a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a <= c
b <= 10
```

and the following expression is false:

```
b <= a
```

The last relational operator is !=, which is the not-equal operator. It determines whether the operand on its left is different than (i.e., _not_ equal to) the operand on its right, which is the opposite of the == operator. As before, if a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a != b
b != c
```

These expressions are true because a is _not_ equal to b and b is _not_ equal to c. However, the following expression is false because a _is_ equal to c:

```
a != c
```

Table 4-2 shows other relational expressions and their true or false values.

| Expression | Value |
| :--- | :--- |
| x < y | False, because x is not less than y. |
| x > y | True, because x is greater than y. |
| x >= y | True, because x is greater than or equal to y. |
| x <= y | False, because x is not less than or equal to y. |
| y != x | True, because y is not equal to x. |
