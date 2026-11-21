
requires a 5 percent commission, it is not reasonable to test every possible dollar amount using the following code:

```
switch (saleAmount)
{
    case 1:
        commRate = .05;
        break;
    case 2:
        commRate = .05;
        break;
    case 3:
        commRate = .05;
        break;
    // ...and so on for several hundred more cases
}
```

With 500 different dollar values resulting in the same commission, one test–if (saleAmount <= 500)—is far more reasonable than listing 500 separate cases.

## TWO TRUTHS AND A LIE: MAKING DECISIONS USING THE switch STATEMENT

- 1. In a switch statement, the keyword case is followed by one of the possible values that might equal the switch expression, and a colon follows the value.
- 2. The keyword break always terminates a switch structure at the end of each case.
- 3. A switch statement does not need to contain a default case.

## USING THE CONDITIONAL OPERATOR

The conditional operator is used as an abbreviated version of the if-else statement; it requires three expressions separated with a question mark and a colon. Like the switch structure, you never are required to use the conditional operator. Rather, it is simply a convenient shortcut, especially when you want to use the result immediately as an expression. The syntax of the conditional operator is:

```
testExpression ? trueResult : falseResult;
```

> Unary operators use one operand; binary operators use two. The conditional operator ? is ternary because it requires three arguments: a test expression and true and false result expressions. The conditional operator is the only ternary operator in C++.

The first expression, testExpression, is evaluated as true or false. If it is true, then the entire conditional expression takes on the value of the expression following the question mark (trueResult). If the value of the testExpression is false, then the entire expression takes on the value of falseResult. For example, consider the following statement:

```
biggerNum = (a > b) ? a : b;
```

This statement evaluates a > b. If a is greater than b, then the entire conditional expression takes the value of a, which then is assigned to biggerNum. If a is not greater than b, then the expression assumes the value of b, and b is assigned to biggerNum.

The conditional operator is most often used when you want to use the result as an expression without creating an intermediate variable. For example, suppose an income tax program has declared doubles for tax owed when calculated using a standard formula and when calculated using an alternative minimum-tax formula. A taxpayer is required to make a quarterly payment that is one-fourth of the larger of the two values. A usable statement might be as follows:

```
double payment = ((altMinTax > stdTax) ? altMinTax : stdTax) / 4;
```

This code provides the same results as the following:

```
double payment;
if (altMinTax > stdTax)
    payment = altMinTax / 4;
else
    payment = stdTax / 4;
```

As another example, a conditional operator can be used directly in an output statement such as the following:

```
Console.WriteLine((testScore >= 60) ? "Pass" : "Fail");
```

Conditional expressions are frequently more difficult to read than if-else statements, but they can be used in places where if-else statements cannot.

## TWO TRUTHS AND A LIE: USING THE CONDITIONAL OPERATOR

- 1. If j = 2 and k = 3, then the value of the following expression is 2:
   `int m = j < k ? j : k;`
- 2. If j = 2 and k = 3, then the value of the following expression is "yes":
   `string ans = j < k ? "yes" : "no";`
- 3. If j = 2 and k = 3, then the value of the following expression is 5:
   `int n = j > k ? j + k : j * k;`

The true statement is #2. If j = 2 and k = 3, then the value of the expression int m = j < k ? j : k; is 2 because j is not greater than k and the result is j, which is 2.

## USING THE NOT OPERATOR

You use the **NOT operator**, which is written as an exclamation point (!), to negate the result of any Boolean expression. Any expression that evaluates as `true` becomes `false` when preceded by the NOT operator, and any `false` expression preceded by the NOT operator becomes `true`.

For example, suppose a monthly car insurance premium is $200 if the driver is younger than age 26 and $125 if the driver is age 26 or older. Each of the following `if` statements (which have been placed on single lines for convenience) correctly assigns the premium values.

```
if(age < 26) premium = 200; else premium = 125;
if((age < 26)) premium = 125; else premium = 200;
if(age >= 26) premium = 125; else premium = 200;
if((age >= 26)) premium = 200; else premium = 125;
```

The statements with the NOT operator are somewhat more difficult to read, particularly because they require the double set of parentheses, but the result is the same in each case. Using the NOT operator is clearer when the value of a Boolean variable is tested. For example, a variable initialized as `bool oldEnough = (age >= 25);` can become part of the relatively easy-to-read expression `if(!oldEnough)...`.

> **NOTE** The NOT operator has higher precedence than the AND and OR operators. For example, suppose you have declared two Boolean variables named `ageOverMinimum` and `ticketsUnderMinimum`. The following expressions are evaluated in the same way:
> `ageOverMinimum && !ticketsUnderMinimum`
> `ageOverMinimum && !(ticketsUnderMinimum)`

> **UPDATE** Augustus de Morgan was a 19th-century mathematician who originally observed the following:
> `!(a && b) is equivalent to !a || !b`
> `!(a || b) is equivalent to !a && !b`

T T F

## TWO TRUTHS AND A LIE: USING THE NOT OPERATOR

- 1. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
   `p = !q || !r;`
- 2. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
   `p = !(q && !r);`
- 3. Assume `p`, `q`, and `r` are all Boolean variables that have been assigned the value `true`. After the following statement executes, the value of `p` is still `true`.
   `p = !(b || !r);`

The false statement is #2. `p` and `q` are all Boolean variables that have been assigned the value `true`. After `p = !(b || !r);` executes, the value of `p` is `false`. First `b` is evaluated as `true`, so the entire expression within the parentheses is `true`. The leading NOT operator reverses that result to `false` and assigns it to `p`.

## AVOIDING COMMON ERRORS WHEN MAKING DECISIONS

New programmers frequently make errors when they first learn to make decisions. As you have seen, the most frequent errors include the following:

- Using the assignment operator instead of the comparison operator when testing for equality
- Inserting a semicolon after the Boolean expression in an if statement instead of after the entire statement is completed
- Failing to block a set of statements with curly braces when several statements depend on the if or the else statement
- Failing to include a complete Boolean expression on each side of an && or || operator in an if statement

In this section, you will learn to avoid other types of errors with if statements. Programmers often make errors at the following times:

- When performing a range check incorrectly or inefficiently
- When using the wrong operator with AND and OR
- Using NOT incorrectly

## PERFORMING ACCURATE AND EFFICIENT RANGE CHECKS

When new programmers must make a range check, they often introduce incorrect or inefficient code into their programs. A range check is a series of if statements that determine whether a value falls within a specified range. Consider a situation in which salespeople can receive one of three possible commission rates based on their sales. For example, a sale totaling $1000 or more earns the salesperson an 8% commission, a sale totaling $500 through $999 earns 6% of the sale amount, and any sale totaling $499 or less earns 5%. Using three separate if statements to test single Boolean expressions might result in some incorrect commission assignments. For example, examine the following code:

```
if (saleAmount >= 1000)
    commissionRate = 0.08;
if (saleAmount >= 500)
    commissionRate = 0.06;
if (saleAmount < 499)
    commissionRate = 0.05;
```

**DON'T DO IT**

Although it was not the programmer's intention, both of the first two if statements are true for any saleAmount greater than or equal to 1000.

In this example, saleAmount is assumed to be an integer. As long as you are dealing with whole dollar amounts, the expression if (saleAmount >= 1000) can be expressed just as well as if (saleAmount > 999). If saleAmount was a floating-point variable, the preceding code would fail to assign a commission rate for sales from $499.01 through $499.99.
