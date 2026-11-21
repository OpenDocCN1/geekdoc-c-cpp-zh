
## How to use the logical operators

Figure 5-2 shows how to use the logical operators to code a compound Boolean expression that consists of two or more Boolean expressions. For example, the first compound expression in this figure uses the && operator. As a result, it evaluates to true if both the expression before the && operator and the expression after the && operator evaluate to true. Conversely, the second compound expression uses the || operator. As a result, it evaluates to true if either the expression before the || operator or the expression after the || operator evaluates to true.

When you use the && and || operators, the second expression is only evaluated if necessary. To illustrate, suppose that the value of subtotal in the first example is less than 250. Then, the first expression evaluates to false. That means that the entire expression evaluates to false regardless of the value of the second expression. As a result, the second expression isn’t evaluated.

You can also use two or more logical operators in the same expression, as illustrated by the third and fourth examples. When you do, you should know that And operations are performed before Or operations. In addition, both arithmetic and relational operations are performed before logical operations. If you need to change this sequence or if there’s any doubt about how an expression will be evaluated, you can use parentheses to control or clarify the sequence.

If necessary, you can use the Not operator (!) to reverse the value of an expression as illustrated by the last example in this figure. Because this can create code that’s difficult to read, however, you should avoid using this operator whenever possible. For example, instead of coding

```
! (subtotal < 100)
```

you can code

```
subtotal >= 100
```

Although both expressions return the same result, the second expression is easier to read.

## Logical operators

| Operator | Name | Description |
|---|---|---|
| && | And | Returns a true value if both expressions are true. The second expression is evaluated only if necessary. |
| || | Or | Returns a true value if either expression is true. The second expression is evaluated only if necessary. |
| ! | Not | Reverses the value of the expression. |

## Examples

```
subtotal >= 250 && subtotal < 500
timeInService <= 4 || timeInService >= 12
date > startDate && date < expirationDate || isValid == true
(thisYTD > lastYTD) || empType=="Part time") && startYear < currentYear
! (counter++ >= years)
```

## Description

- You can use the logical operators to create a Boolean expression that combines two or more Boolean expressions.
- By default, Not operations are performed first, followed by And operations, and then Or operations. These operations are performed after arithmetic operations and relational operations.
- You can use parentheses to change the sequence in which the operations will be performed or to clarify the sequence of operations.

## How to code conditional statements

Now that you know how to code Boolean expressions, you’re ready to learn how to code conditional statements. These statements include the if-else statement and the switch statement.

## How to code if-else statements

Figure 5-3 shows how to use the if-else statement (or just if statement) to control the logic of your programs. This type of statement is the primary logical statement of all programming languages. It is the C++ implementation of a control structure known as the selection structure because it lets you select different actions based on the results of Boolean expressions.

In the syntax summary in this figure, the brackets [ ] indicate that a clause is optional, and the ellipsis (...) indicates that the preceding element can be repeated as many times as needed. In other words, this syntax shows that you can code an if clause with or without else if clauses or an else clause. It also shows that you can code as many else if clauses as you need.

When an if statement is executed, C++ begins by evaluating the Boolean expression in the if clause. If it’s true, the statements within this clause are executed and the rest of the clauses in the if-else statement are skipped. If it’s false, C++ evaluates the first else if clause (if there is one). If its Boolean expression is true, the statements within this else if clause are executed and the rest of the if-else statement is skipped. Otherwise, C++ evaluates the next else if clause. This continues with any remaining else if clauses. Finally, if none of the clauses contains a Boolean expression that evaluates to true, C++ executes the statements in the else clause. If the statement doesn’t include an else clause, C++ doesn’t execute any statements.

When coding if-else statements, it’s often a good coding practice to code a set of braces for each clause. However, if a clause only contains a single statement, you can omit the braces. Although omitting the braces saves you some typing and takes up less vertical space, coding the braces makes it easier to identify the statements for each clause, and it makes it easier for you to add more statements later.

In C++, whenever you use braces, you define a block of code. If you declare a variable within a block, that variable is available only to the other statements in the block. This can be referred to as block scope. As a result, if you need to access a variable outside of an if statement, you should declare it before the if statement.

When coding if statements, it’s a common practice to code one if statement within another if statement. This is known as nested if statements. When you code nested if statements, it’s a good practice to indent the nested statements and their clauses. This clearly identifies where the nested statement begins and ends. In the last example in this figure, you can see that C++ will execute the nested if statement only if the customer type is R. Otherwise, it executes the statements in the outer else clause.

## The syntax of the if-else statement

```
if (booleanExpression) { statements }
[else if (booleanExpression) { statements }] ...
else { statements }
```

## If statements without else if or else clauses

### With a single statement

```
if (subtotal > 100)
discountPercent = .2;
```

### With a block of statements

```
if (subtotal >= 100)
{
discountPercent = .2;
status = "Bulk rate";
}
```

## An if statement with an else clause

```
if (subtotal >= 100)
discountPercent = .2;
else
discountPercent = .1;
```

## An if statement with else if and else clauses

```
if (subtotal >= 100 && subtotal < 200)
discountPercent = .2;
else if (subtotal >= 200 && subtotal < 300)
discountPercent = .3;
else if (subtotal >= 300)
discountPercent = .4;
else
discountPercent = .1;
```

## Nested if statements

```
if (customerType == 'R') // begin nested if
{
if (subtotal >= 100)
discountPercent = .2;
else
discountPercent = .1;
} // end nested if
else // customerType isn't 'R'
{
discountPercent = .4;
}
```

## Description

- An if-else statement, or just if statement, always contains an if clause. In addition, it can contain one or more else if clauses and a final else clause.
- If a clause requires just one statement, you don't have to enclose the statement in braces. You can just end the clause with a semicolon.
- If a clause requires more than one statement, you enclose the block of statements in braces.

## How to code switch statements

Figure 5-4 shows how to use the switch statement. This is the C++ implementation of a control structure known as the case structure, which lets you code different actions for different cases. The switch statement can sometimes be used in place of an if statement with else if clauses.

To code a switch statement, you start by coding the switch keyword followed by a switch expression. This expression must evaluate to one of the data types listed in this figure. After the switch expression, you can code one or more case labels that represent the possible values of the switch expression. Then, when the switch expression matches the value specified by a case label, the statements that follow the label are executed. A switch statement can also contain a default label that identifies the statements that are executed if none of the values specified by the case labels match the switch expression. All of these labels are coded within the switch statement braces, and each label must be followed by a colon.

In addition to the other statements for a case, you can code a break statement to exit the switch statement. If you don't code a break statement at the end of a case, execution will fall through to the next case. This technique is typically used to perform the same set of statements for two or more cases.

The first example in this figure shows how to code a switch statement that sets the discount percent based on the values in a character variable named customerType. If the customer type is R, the discount percent is set to .1. If the customer type is C, the discount percent is set to .2. Otherwise, the discount percent is set to the default value of 0.

Even though the default label is the last label, it's good coding practice to end with a break statement because another case might follow it at a later time. Although you can code the case and default labels in any sequence, it's a common practice to code the default label last.

The second example is similar but it doesn't include a default label. Because of that, no code will be executed if none of the values in the case labels match the switch expression. The other difference is that the first case label doesn't include any statements. So if the customer type is R, execution will fall through to the next case label. Thus the discount percent will be set to .2 if the customer type is either R or C.

When you use a switch statement, you can code if statements within the cases of the statement. You can also code switch statements within the cases of another switch statement. That can make switch statements more useful. In general, though, most programmers prefer to use if-else statements instead of switch statements because if-else statements aren't as limited.
