two Boolean expressions, as shown in Figure 3-26. You use a logical AND operator to create a compound Boolean expression in which two conditions must be true for the entire expression to evaluate as true.

```
if(numVisits > 5 && annualSpent >= 1000)
    cout << "Apply discount" << endl;
```

Figure 3-26 Selection using a logical AND operator

You can also write the logical expression above using parentheses to indicate explicitly how the expressions should be evaluated. For example, you can write the following expression using the extra sets of parentheses surrounding the logical expressions:
```
if((numVisits > 5) && (annualSpent >= 1000))
    cout << "Apply discount" << endl;
```
This code executes the same way as the version without the extra parentheses, but it makes it clearer to the reader that the value of numVisits > 5 will be determined, then, if that result is true, the value of annualSpent >= 1000 will be determined.

Do not forget a semicolon between the operands (&&) in a logical AND operation. The compiler will not issue an error if a semicolon is missing; it’s just optional however.

You read the code in Figure 3-26 as “if numVisits is greater than 5 and annualSpent is greater than or equal to 1000, display “Apply discount.”” The logic of the code in Figure 3-26 is identical to the diagram shown in Figure 3-25. As with the nested ifs, if the first expression (numVisits > 5) is not evaluated as true, then the second expression (annualSpent >= 1000) is not evaluated. In other words, the expressions in each part of an AND expression are evaluated only as much as necessary to determine whether the entire expression is true or false. This feature is called short-circuit evaluation. With the AND operator, both Boolean expressions must be true before the action in the statement can occur, so if the first expression is false, the second expression is never evaluated, because its value does not matter.

In many AND selections, if the first expression is evaluated as false, you might not care whether the second expression is evaluated. However, if you write “tricky” code like the following, you might mislead those who read your code:
```
if(++firstNum == 5 && secondNum)
    cout << “Same message” << endl;
```
In this example, if the value of ++firstNum is 0, the second part of the if will never execute and secondNum will neither be increased nor evaluated. Someone reading your code however, might easily assume secondNum is increased.

When you use the logical AND operator, you must include a complete Boolean expression on each side of the &&. For example, suppose you want to indicate that a pay rate is valid if it is at least $6.00 but no more than $12.00. You might be tempted to write the following:

```
if(payRate >= 6.00 && <= 12.00)
    cout << "Valid" << endl;
```

**DON'T DO IT**
Each side of && must contain a full Boolean expression.