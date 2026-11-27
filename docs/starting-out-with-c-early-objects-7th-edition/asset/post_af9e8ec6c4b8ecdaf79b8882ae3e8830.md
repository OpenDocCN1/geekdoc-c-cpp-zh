
decimal places of precision.

## 22. Stock Transaction Program

Last month, Joe purchased 100 shares of stock.

Here are the details of the purchase:

- When Joe purchased the stock, he paid $32.87 per share.
- Joe paid his stock broker a commission that amounted to 2% of the amount he paid for the stock.

Two months later Joe sold the stock. Here are the details of the sale:

- He sold the stock for $33.92 per share.
- He paid his stock broker another commission that amounted to 2% of the amount he received for the stock.

Write a program that displays the following information:

- The amount of money Joe paid for the stock.
- The amount of commission Joe paid his broker when he bought the stock.
- The amount that Joe sold the stock for.
- The amount of commission Joe paid his broker when he sold the stock.
- The amount of profit or loss that Joe had after selling his stock and paying both broker commissions.

## 23. Using Files—Storing and Retrieving Numbers:

For this assignment you will write two programs:

Program 1: Write a program that asks the user to enter five floating-point numbers. The program should write the numbers to a file and save all five numbers in the file.

Program 2: Write a program that opens the file created by Program 1, reads the five numbers, and displays them. The program should also calculate and display the sum of the five numbers.

## 24. Using Files—Monthly Sales Tax Modification

Modify the program you wrote for Programming Challenge 13 (Monthly Sales Tax) so it writes its output to a file instead of to the screen. After the program has finished running, print the contents of the file.

## 25. Using Files—Average Rainfall Modification

Modify the program you wrote for Programming Challenge 7 (Average Rainfall) so it reads its input from a file instead of from the keyboard. Sample data to test your program can be found in the Rainfall.dat file.

## CHAPTER 4 Making Decisions

### TOPICS

- 4.1 Relational Operators
- 4.2 The if Statement
- 4.3 The if/else Statement
- 4.4 The if/elif/else Statement
- 4.5 Menu-Driven Programs
- 4.6 Nested if Statements
- 4.7 Logical Operators
- 4.8 Validating User Input
- 4.9 More About Variable Definitions and Scope
- 4.10 Comparing Characters and Strings
- 4.11 The Conditional Operator
- 4.12 The switch Statement
- 4.13 Enumerated Data Types
- 4.14 Testing for File Open Errors
- 4.15 Focus on Testing and Debugging: Validating Output Results
- 4.16 Green Fields: Landscaping Case Study—Part 2
- 4.17 Tying It All Together: Fortune Teller

### 4.1 Relational Operators

CONCEPT: Relational operators allow you to compare numeric values and char values and determine whether one is greater than, less than, equal to, or not equal to another.

So far, the programs you have written follow this simple scheme:

- Gather input from the user.
- Perform one or more calculations.
- Display the results on the screen.

Computers are good at performing calculations, but they are also quite adept at comparing values to determine if one is greater than, less than, or equal to, the other. These types of operations are valuable for tasks such as examining sales figures, determining profit and loss, checking a bank account balance for an overdrawn balance, and validating the data input given by a user.

Numeric data is compared in C++ by using relational operators. Characters can also be compared with these operators, because characters are considered numeric values in C++. Each relational operator determines whether a specific relationship exists between two values. For example, the greater-than operator (>) determines if a value is greater than another. The less-than operator (<) determines if one value is less than another. Table 4-1 lists all of C++'s relational operators.

### Table 4-1 Relational Operators

| Relational Operators | Meaning |
|---|---|
| > | Greater than |
| < | Less than |
| >= | Greater than or equal to |
| <= | Less than or equal to |
| == | Equal to |
| != | Not equal to |

NOTE: All the relational operators are binary operators with left-to-right associativity. Recall that associativity is the order in which an operator works with its operands.

All of the relational operators are binary. This means they use two operands. Here is an example of an expression using the greater-than operator:

```
x > y
```

This expression is called a relational expression. It is used to determine whether x is greater than y. The following expression determines whether x is less than y:

```
x < y
```

### The Value of a Relationship

So, how are relational expressions used in a program? Remember, all expressions have a value. Relational expressions are Boolean expressions, which means their value can only be true or false. If x is greater than y, the expression x > y will be true, while the expression y == x will be false.

The == operator determines whether the operand on its left is equal to the operand on its right. If both operands have the same value, the expression is true. Assuming that a is 4, the following expression is true:

```
a == 4
```

But the following is false:

```
a == 2
```

WARNING! Notice the equality operator is two = symbols together. Don't confuse this operator with the assignment operator, which is one = symbol. The == operator determines if a variable is equal to another value, but the = operator assigns the value on the operator's right to the variable on its left. There will be more about this later in the chapter.

A couple of the relational operators actually test for two relationships. The >= operator determines whether the operand on its left is greater than or equal to the operand on its right. Assuming that a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a >= c
c >= a
```

But the following is false:

```
a >= b
```

The <= operator determines whether the operand on its left is less than or equal to the operand on its right. Once again, assuming that a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a <= c
c <= a
```

But the following is false:
b <= a

The last relational operator is !=, which is the not-equal operator. It determines whether the operand on its left is not equal to the operand on its right, which is the opposite of the == operator. As before, assuming a is 4, b is 6, and c is 4, both of the following expressions are true:

```
a != b
b != c
```

These expressions are true because a is not equal to b and b is not equal to c. But the following expression is false because a is equal to c:

```
a != c
```

Table 4-2 shows other relational expressions and their true or false values.

### Table 4-2 Example Relational Expressions
(Assume x is 10 and y is 7.)

| Expression | Value |
|---|---|
| x < y | false, because x is not less than y. |
| x > y | true, because x is greater than y. |
| x >= y | true, because x is greater than or equal to y. |
| x <= y | false, because x is not less than or equal to y. |
| y != x | true, because y is not equal to x. |

### What Is Truth?

If a relational expression can evaluate to either true or false, how are those values represented internally in a program? How does a computer store true in memory? How does it store false?

As you saw in Program 2-16, those two abstract states are converted to numbers. This can be confusing because, in C++, new programmers often believe C++'s zero is considered false and any non-zero value is considered true. The C++ keyword false is stored as 0 and the keyword true is stored as 1. And when a relational expression is false it evaluates to 0. However, when a relational expression is true it does not always evaluate to 1. Though it usually does, it can actually evaluate to any non-zero value.

To illustrate this more fully, look at Program 4-1.

### Program 4-1

```
// This program displays the values of true and false states.
#include <iostream>
using namespace std;

int main()
{
   bool boolValue;

   cout << "true = " << true << endl;
   cout << "false = " << false << endl;

   boolValue = (5 == 5);
   cout << "5 == 5 = " << boolValue << endl;

   boolValue = (5 == 6);
   cout << "5 == 6 = " << boolValue << endl;

   return 0;
}
```

### Program Output

```
true = 1
false = 0
5 == 5 = 1
5 == 6 = 0
```

Let's examine the statements containing the relational expressions a little closer:

```
boolValue = (x > y);
boolValue = (y > x);
```
