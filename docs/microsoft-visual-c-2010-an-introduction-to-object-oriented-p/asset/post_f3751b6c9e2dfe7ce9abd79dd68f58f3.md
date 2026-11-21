
![](img/f1b4a785ba4bd1b5fcca58e87f49466a_189_0.png)

Figure 4-22 Typical execution of the DivisionBasedOnMajor program

## Making Decisions Using the switch Statement

- 1. In a switch statement, the keyword case is followed by one of the possible values that might equal the switch expression, and a colon follows the value.
- 2. The keyword break always terminates a switch structure at the end of each case.
- 3. A switch statement does not need to contain a default case.

The false statement is #2. The keyword break usually terminates a switch structure at the end of each case.

## Using the Conditional Operator

The conditional operator is used as an abbreviated version of the if-else statement; it requires three expressions separated with a question mark and a colon. Like the switch structure, using the conditional operator is never required. Rather, it is simply a convenient shortcut, especially when you want to use the result immediately as an expression. The syntax of the conditional operator is:

```
testExpression ? trueResult : falseResult;
```

The first expression, testExpression, is evaluated as true or false. If it is true, then the entire conditional expression takes on the value of the expression following the question mark (trueResult). If the value of the testExpression is false, then the entire expression takes on the value of falseResult. For example, consider the following statement:

```
biggerNum = (a > b) ? a : b;
```

This statement evaluates a > b. If a is greater than b, then the entire conditional expression takes the value of a, which then is assigned to biggerNum. If a is not greater than b, then the expression assumes the value of b, and b is assigned to biggerNum.

The conditional operator is most often used when you want to use the result as an expression without creating an intermediate variable. For example, a conditional operator can be used directly in an output statement such as the following:

```
Console.WriteLine((testScore >= 60) ? "Pass" : "Fail");
```

Conditional expressions are frequently more difficult to read than if-else statements, but they can be used in places where if-else statements cannot.

## Using the Conditional Operator

- 1. If j = 2 and k = 3, then the value of the following expression is 2:
   ```
   int m = j < k ? j : k;
   ```
- 2. If j = 2 and k = 3, then the value of the following expression is "yes":
   ```
   string ans = j < k ? "yes" : "no";
   ```
- 3. If j = 2 and k = 3, then the value of the following expression is 5:
   ```
   int n = j > k ? j + k : j * k;
   ```

The false statement is #3. If j = 2 and k = 3, then the value of the expression int n = j > k ? j + k : j * k; is 6, not 5, because j is not greater than k and the false result is j * k, which is 2 * 3.

## Using the NOT Operator

You use the NOT operator, which is written as an exclamation point (!), to negate the result of any Boolean expression. Any expression that evaluates as true becomes false when preceded by the ! operator, and any false expression preceded by the ! operator becomes true.

For example, suppose a monthly car insurance premium is $200 if the driver is younger than age 26 and $125 if the driver is age 26 or older. Each of the following if statements (which have been placed on single lines for convenience) correctly assigns the premium values.

> In Chapter 2, you learned that an exclamation point and equal sign together form the "not equal to" operator.

```
if(age < 26) premium = 200; else premium = 125;
if(!(age < 26)) premium = 125; else premium = 200;
if(age >= 26) premium = 125; else premium = 200;
if(!(age >= 26)) premium = 200; else premium = 125;
```

The statements with the ! operator are somewhat more difficult to read, particularly because they require the double set of parentheses, but the result is the same in each case. Using the ! operator is clearer when the value of a Boolean variable is tested. For example, a variable initialized as bool oldEnough = (age > 15); can become part of the relatively easy-to-read expression if(!oldEnough) ...

> The ! operator has higher precedence than the && and || operators. For example, suppose you have declared two Boolean variables named ageOverMinimum and ticketsUnderMinimum. The following expressions are evaluated in the same way:
> ageOverMinimum && !ticketsUnderMinimum
> ageOverMinimum && (ticketsUnderMinimum)

> Augustus de Morgan was a 19th-century mathematician who originally observed the following:
> !(a && b) is equivalent to !a || !b
> !(a || b) is equivalent to !(a && b)

## Using the NOT Operator

- 1. Assume p, q, and r are all Boolean variables that have been assigned the value true. After the following statement executes, the value of p is still true.
   ```
   p = !b || r;
   ```
- 2. Assume p, q, and r are all Boolean variables that have been assigned the value true. After the following statement executes, the value of p is still true.
   ```
   p = !(b && !r);
   ```
- 3. Assume p, q, and r are all Boolean variables that have been assigned the value true. After the following statement executes, the value of p is still true.
   ```
   p = !(b || !r);
   ```

The statement is #3. If p, q, and r are all Boolean variables that have been assigned the value true. After p = !(b || !r) executes, the value of p is false. First b is evaluated as true, so the entire expression within the parentheses is true. The leading NOT operator reverses that result to false and assigns it to p.

## Avoiding Common Errors When Making Decisions

New programmers frequently make errors when they first learn to make decisions. As you have seen, the most frequent errors include the following:

- Using the assignment operator (=) instead of the comparison operator (==) when testing for equality
- Inserting a semicolon after the Boolean expression in an if statement instead of using it after the entire statement is completed
- Failing to block a set of statements with curly braces when several statements depend on the if or the else statement
- Failing to include a complete Boolean expression on each side of an && or || operator in an if statement

In this section, you will learn to avoid other types of errors with if statements. Programmers often make errors at the following times:

- When performing a range check incorrectly or inefficiently
- When using the wrong operator with && and ||
- Using ! incorrectly

### Performing Accurate and Efficient Range Checks

When new programmers must make a range check, they often introduce incorrect or inefficient code into their programs. A range check is a series of if statements that determine whether a value falls within a specified range. Consider a situation in which salespeople can receive one of three possible commission rates based on their sales. For example, a sale totaling $1000 or more earns the salesperson an 8% commission, a sale totaling $500 through $999 earns 6% of the sale amount, and any sale totaling $499 or less earns 5%. Using three separate if statements to test single Boolean expressions might result in some incorrect commission assignments. For example, examine the following code:

```
if(saleAmount >= 1000)
commissionRate = 0.08;
if(saleAmount > 500)
commissionRate = 0.06;
if(saleAmount <= 499)
commissionRate = 0.05;
```

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_192_0.png)

In this example, saleAmount is assumed to be an integer. As long as you are dealing with whole dollar amounts, the expression if (saleAmount >= 1000) can be expressed just as well as if (saleAmount > 999). If saleAmount was a floating-point variable, the preceding code would fail to assign a commission rate for sales from $499.01 through $499.99.

Using this code, if a saleAmount is $5000, the first if statement executes. The Boolean expression (saleAmount >= 1000) evaluates as true, and 0.08 is correctly assigned to commissionRate. However, the next if expression, (saleAmount > 500), also evaluates as true, so the commissionRate, which was 8%, is incorrectly reset to 6%.

A partial solution to this problem is to use an else statement following the if(saleAmount >= 1000) expression:

```
if(saleAmount >= 1000)
 commissionRate = 0.08;
 else if (saleAmount > 500)
 commissionRate = 0.06;
 else if(saleAmount <= 499)
 commissionRate = 0.05;
```

> If the expression reaches this point, the expression is always true, so it is a waste of time to make this decision.

The last two logical tests in this code are sometimes called else-if statements because each else and its subsequent if are placed on the same line. When the else-if format is used to test multiple cases, programmers frequently forego the traditional indentation and align each else-if with the others.

With this code, when the saleAmount is $5000, the expression (saleAmount >= 1000) is true and the commissionRate becomes 8%; then the entire if structure ends. When the saleAmount is not greater than or equal to $1000 (for example, $800), the first if expression is false and the else statement executes and correctly sets the commissionRate to 6%.

This version of the code works, but it is somewhat inefficient. When the saleAmount is any amount that is at least $500, either the first if sets commissionRate to 8% for amounts of at least $1000, or its else sets commissionRate to 6% for amounts of at least $500. In either of these two cases, the Boolean value tested in the next statement, if(saleAmount < 499), is always false. After you know that the saleAmount is not at least $500, rather than asking if(saleAmount <= 499), it is easier and more efficient to use an else. If the saleAmount is not at least $1000 and is also not at least $500, it must by default be less than or equal to $499. The improved code is as follows:

```
if(saleAmount >= 1000)
 commissionRate = 0.08;
 else if(saleAmount >= 500)
 commissionRate = 0.06;
 else commissionRate = 0.05;
```

In other words, because this example uses three commission rates, two boundaries should be checked. If there were four rates, there would be three boundaries to check, and so on.

Within a nested if-else, it is most efficient to first ask the question that is most likely to be true. In other words, if you know that a large
