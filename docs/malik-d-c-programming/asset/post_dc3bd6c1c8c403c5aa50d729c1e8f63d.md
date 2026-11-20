
Table 4-3 defines the operator ! (not). When you use the ! operator, !true is false and !false is true. Putting ! in front of a logical expression reverses the value of that logical expression.

## TABLE 4-3 The ! (Not) Operator

| Expression | !(Expression) |
|---|---|
| true (nonzero) | false (0) |
| false (0) | true (1) |

## EXAMPLE 4-10

| Expression | Value | Explanation |
|---|---|---|
| ! ('A' > 'B') | true | Because 'A' > 'B' is false, ! ('A' > 'B') is true. |
| ! (6 <= 7) | false | Because 6 <= 7 is true, ! (6 <= 7) is false. |

Table 4-4 defines the operator && (and). From this table, it follows that Expression1 && Expression2 is true if and only if both Expression1 and Expression2 are true; otherwise, Expression1 && Expression2 evaluates to false.

## TABLE 4-4 The && (And) Operator

| Expression1 | Expression2 | Expression1 && Expression2 |
|---|---|---|
| true (nonzero) | true (nonzero) | true (1) |
| true (nonzero) | false (0) | false (0) |
| false (0) | true (nonzero) | false (0) |
| false (0) | false (0) | false (0) |

## EXAMPLE 4-11

| Expression | Value | Explanation |
|---|---|---|
| (14 >= 5) && ('A' < 'B') | true | Because (14 >= 5) is true, ('A' < 'B') is true, and true && true is true, the expression evaluates to true. |
| (24 >= 35) && ('A' < 'B') | false | Because (24 >= 35) is false, ('A' < 'B') is true, and false && true is false, the expression evaluates to false. |

Table 4-5 defines the operator || (or). From this table, it follows that Expression1 || Expression2 is true if and only if at least one of the expressions, Expression1 or Expression2, is true; otherwise, Expression1 || Expression2 evaluates to false.

## TABLE 4-5 The || (Or) Operator

| Expression1 | Expression2 | Expression1 || Expression2 |
|---|---|---|
| true (nonzero) | true (nonzero) | true (1) |
| true (nonzero) | false (0) | true (1) |
| false (0) | true (nonzero) | true (1) |
| false (0) | false (0) | false (0) |

## EXAMPLE 4-12

| Expression | Value | Explanation |
|---|---|---|
| (14 >= 5) || ('A' > 'B') | true | Because (14 >= 5) is true, ('A' > 'B') is false, and true || false is true, the expression evaluates to true. |
| (24 >= 35) || ('A' > 'B') | false | Because (24 >= 35) is false, ('A' > 'B') is false, and false || false is false, the expression evaluates to false. |
| ('A' <= 'a') || (7 != 7) | true | Because ('A' <= 'a') is true, (7 != 7) is false, and true || false is true, the expression evaluates to true. |

## Order of Precedence

Complex logical expressions can be difficult to evaluate. Consider the following logical expression:

```
11 > 5 || 6 < 15 && 7 >= 8
```

This logical expression yields different results, depending on whether || or && is evaluated first. If || is evaluated first, the expression evaluates to false. If && is evaluated first, the expression evaluates to true.

An expression might contain arithmetic, relational, and logical operators, as in the expression:

```
5 + 3 <= 9 && 2 > 3
```

To work with complex logical expressions, there must be some priority scheme for evaluating operators. Table 4-6 shows the order of precedence of some C++ operators, including the arithmetic, relational, and logical operators. (See Appendix B for the precedence of all C++ operators.)

## TABLE 4-6 Precedence of Operators

| Operators | Precedence |
|---|---|
| !, +, - (unary operators) | first |
| *, /, % | second |
| +, - | third |
| <, <=, >, >= | fourth |
| ==, != | fifth |
| && | sixth |
| || | seventh |
| = (assignment operator) | last |

> **NOTE** In C++, `&` and `|` are also operators. The meaning of these operators is different from the meaning of `&&` and `||`. Using `&` in place of `&&` or `|` in place of `||`—as might result from a typographical error—would produce very strange results.

Using the precedence rules in an expression, relational and logical operators are evaluated from left to right. Because relational and logical operators are evaluated from left to right, the associativity of these operators is said to be from left to right.

Example 4-13 illustrates how logical expressions consisting of variables are evaluated.

## EXAMPLE 4-13

Suppose you have the following declarations:

```
bool found = true;
int age = 20;
double hours = 45.30;
double overTime = 15.00;
int count = 20;
char ch = 'B';
```

Consider the following expressions:

| Expression | Value / Explanation |
|---|---|
| `!found` | `false` Because found is true, !found is false. |
| `hours > 40.00` | `true` Because hours is 45.30 and 45.30 > 40.00 is true, the expression hours > 40.00 evaluates to true. |
| `!age` | `false` age is 20, which is nonzero, so age evaluates to true. Therefore, !age is false. |
| `!found && (age >= 18)` | `false` !found is false; age > 18 is 20 > 18 is true. Therefore, !found && (age >= 18) is false && true, which evaluates to false. |
| `!(found && (age >= 18))` | `false` Now, found && (age >= 18) is true && true, which evaluates to true. Therefore, !(found && (age >= 18)) is true, which evaluates to false. |
| `hours + overtime <= 75.00` | `true` Because hours + overtime is 45.30 + 15.00 = 60.30 and 60.30 <= 75.00 is true, it follows that hours + overtime <= 75.00 evaluates to true. |
| `(count >= 0) && (count <= 100)` | `true` Now, count is 20. Because 20 >= 0 is true, count >= 0 is true. Also, 20 <= 100 is true, so count <= 100 is true. Therefore, (count >= 0) && (count <= 100) is true && true, which evaluates to true. |
| `('A' <= ch && ch <= 'Z')` | `true` Here, ch is 'B'. Because 'A' <= 'Z' is true, 'A' <= ch evaluates to true. Also, because 'B' <= 'Z' is true, ch <= 'Z' evaluates to true. Therefore, ('A' <= ch && ch <= 'Z') is true && true, which evaluates to true. |

Note that if the value of a logical expression is true, it evaluates to 1, and if the value of the logical expression is false, it evaluates to 0. The Web site accompanying this book contains the program Ch4_LogicalOperators.cpp, which evaluates these expressions.

You can insert parentheses into an expression to clarify its meaning. You can also use parentheses to override the precedence of operators. Using the standard order of precedence, the expression:

```
11 > 5 || 6 < 15 && 7 >= 8
```

is equivalent to:

```
11 > 5 || ( 6 < 15 && 7 >= 8)
```

In this expression, 11 > 5 is true, 6 < 15 is true, and 7 >= 8 is false. Substitute these values in the expression 11 > 5 || ( 6 < 15 && 7 >= 8) to get true || ( true && false ) = true || false = true. Therefore, the expression 11 > 5 || ( 6 < 15 && 7 >= 8) evaluates to true.

In C++, logical (Boolean) expressions can be manipulated or processed in either of two ways: by using int variables or by using bool variables. The following sections describe these methods.

## EXAMPLE 4-14

Typically on an economy flight, if either the suitcase dimension (length + width + depth) is more than 108 inches or the weight is more than 50 pounds, then the airline may apply additional charges to the passenger. The following program uses the logical operator || (or) in an if statement to determine if additional charges may be applied to a suitcase.

```
//Chapter 4: Example 4-14
//Program to determine if additional charges are applicable on
//a suitcase accompanying a passenger on an economy flight.

#include <iostream>    //Line 1
#include <iomanip>     //Line 2

using namespace std;   //Line 3

int main()             //Line 4
{                      //Line 5
   double suitcaseDimension;   //Line 6
   double suitcaseWeight;      //Line 7
   double additionalCharges = 0.0;   //Line 8

   cout << fixed << showpoint << setprecision(2);   //Line 9
   cout << "Line 10: Enter suitcase dimensions "   //Line 10
        << "(length + width + depth) in inches: ";   //Line 11
   cin >> suitcaseDimension;                        //Line 12
   cout << endl;                                    //Line 13

   cout << "Line 14: Enter suitcase weight in pounds: ";   //Line 14
   cin >> suitcaseWeight;                             //Line 15
   cout << endl;                                      //Line 16

   if (suitcaseDimension > 108 || suitcaseWeight > 50)   //Line 17
      additional_charges = 50.00;                        //Line 18
