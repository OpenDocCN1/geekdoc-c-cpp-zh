
The code in this example won't compile, because the expression to the right of the &&, <= 12.00, is not a complete Boolean expression that can evaluate as 0 or not 0. You must include the payRate variable on both sides of the && as follows:

```
if(payRate >= 6.00 && payRate <= 12.00)
    cout << "Valid " << endl;
```

Table 3-1 shows how an expression using && is evaluated. An entire expression is true only when the expression on each side of the && is true. Either expression can be a "deal killer," that is, if either expression is false, then the entire comparison is false.

| Value of expression1 | Value of expression2 | Value of expression1 && expression2 |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

Table 3-1 Truth table for the && (logical AND) operator

## USING THE LOGICAL OR OPERATOR

In certain programming situations, only one of two alternatives must be true for some action to take place. Perhaps a store delivers merchandise if a sale amounts to at least $300, or if the customer lives within the local area code, even if the sale total isn't $300. Two if statements could be used to display a "Delivery available" message, as shown in Figure 3-27. (Figure 3-28 shows a diagram of the logic.)

![](img/931ae0131a3043a96531f0f62c6ccd8c_125_0.png)

```
if(saleAmount >= 300)
    cout << "Delivery available" << endl;
else
    if(areaCode == LOCAL_CODE)
        cout << "Delivery available" << endl;
```

Figure 3-27 A nested if in which just one of two conditions must be true

Figure 3-28 Diagram of logic in Figure 3-27

In Figure 3-27, if the saleAmount is at least $300, the conditions for delivery are established, and the areaCode is not evaluated. Only if the saleAmount is less than $300 is the areaCode evaluated; then delivery might or might not be available. Instead of the nested if in Figure 3-27 you could use a logical OR. The **logical OR operator** is created by typing two pipes ( || ) between Boolean expressions. You use a logical OR operator to create a compound Boolean expression in which at least one of two conditions must be true for the entire expression to evaluate as true, as shown in Figure 3-29.

> Do not enter a space between the pipes ( || ) in a logical OR.

```
if(saleAmount >= 300 || areaCode == LOCAL_CODE)
cout << "Delivery available" << endl;
```

Figure 3-29 Selection using a logical OR

Read the statement in Figure 3-29 as “If the saleAmount is greater than or equal to 300 or the areaCode is equivalent to the LOCAL_CODE, then display ‘Delivery available’.”

> With an AND (&&) if the first Boolean expression to the left of && is false, the second expression is not evaluated. With an OR (||), if the first expression is true, the second expression is not evaluated; when the first expression is true, the outcome of the second evaluation does not matter. As with the AND operator, this feature is called short-circuit evaluation.

Table 3-2 shows how C++ evaluates any expression that uses the || operator. When either expression1 or expression2 is true (or both are true), the entire expression is true.

| Value of expression1 | Value of expression2 | Value of expression1 || expression2 |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

Table 3-2 Truth table for the || (logical OR) operator

Just as with the AND operator, a complete Boolean expression is needed on each side of the OR operator. A particularly tricky error can occur when you ignore this rule while testing for equality. The following code seems to be intended to display “Yes” when the value of department is 1 or 2. However, it always displays “Yes” no matter what the value of department.

```
if(department == 1 || 2)
cout << "Yes";
```

For example, when department is 7, the comparison department == 1 evaluates as false. However, the other side of the OR expression, 2, evaluates as 2. In C++, any non-zero value is a true value, so no matter what the value of department, the complete Boolean expression in the if evaluates as true and “Yes” displays.

## PITFALL: USING OR WHEN YOU MEAN AND

Suppose you are told to write a program and “The user should enter 1 or 2. If the user doesn’t enter 1 or 2, issue an error message.” Because the instructions use the word “or,” you might be tempted to write a statement like the following:

```
if (userResponse == 1 || userResponse == 2)
cout << "Incorrect entry" << endl;
```

When you execute a program containing this code, every userResponse—whether 1, 2, or something else—results in the error message. That’s because the expression userResponse == 1 || userResponse == 2 is always true. When userResponse is 1, the first part of the expression is false, but the second part is true. When userResponse is 2, 3, or another value, the first part of the expression is true and the second part is not evaluated. To issue the message when the user types 1 or 2, you can use the following:

```
if (userResponse != 1 && userResponse != 2)
cout << "Incorrect entry" << endl;
```

## COMBINING AND AND OR SELECTIONS

Any number of ANDs and ORs can be combined into a single expression. For example, the following expression bases a 20 percent automobile insurance discount on several factors. The driver must possess each trait in order to receive the discount.

```
if (driverAge > 24 && tickets < 1 && accidents == 0 &&
zipCode == LOWRISK)
discountRate = 0.20;
```

Similarly, you can combine ORs. In the following example, employees in any one of three selected departments receive a $50 raise.

```
if (dept == 2 || dept == 5 || dept == 13)
raise = 50.00;
```

When you combine an AND and an OR in the same expression, the AND takes precedence; that means, it is evaluated first. For example, suppose the rules in a class you take are as follows: In order to pass the class, you must pass either two quizzes, and you must pass the final exam. The logic in the code in Figure 3-30 looks correct, but it is not.

```
if (quiz1 == 'P' || quiz2 == 'P' && finalExam == 'P')
cout << "Pass" << endl;
else
cout << "Fail" << endl;
```

Figure 3-30 Incorrect logic for passing a course in which you must pass one quiz and the final exam

Suppose a student passes quiz1 and quiz2, but fails the final exam. According to the rules described, the student should fail the course. However, in the if statement in Figure 3-30, the value of quiz2 == 'P' && finalExam == 'P' is determined first. The value of this expression is false (or 0) because although the student passed quiz2, the student did not pass the final exam. So the evaluation becomes:

## CHAPTER THREE

```
if (quiz1 == 'P' || A statement evaluated to be false)
    cout << "Pass" << endl;
else
    cout << "Fail" << endl;
```

In this evaluation, because the student passed quiz1, the entire if statement is determined to be true, and "Pass" is displayed—a result that is contrary to the intention.

As you can do with arithmetic expressions, you can override the ordinary precedence of logical expressions by using parentheses. For example, Figure 3-31 shows code that will correctly determine who passes a course in which you must pass one of two quizzes and you must pass the final exam. Because of the parentheses surrounding the OR expression that evaluates the two quiz scores, that result is determined first. If the student has passed at least one of the quizzes, then, and only then, is the finalExam grade evaluated.

```
if ((quiz1 == 'P' || quiz2 == 'P') && finalExam == 'P')
    cout << "Pass" << endl;
else
    cout << "Fail" << endl;
```

Figure 3-31 Correct logic for passing a course in which you must pass one quiz and the final exam

Using parentheses to make your intentions more clear is never wrong. Even when an expression would be evaluated in the desired way without extra parentheses, adding them can help others to more easily understand your programs.

![](img/931ae0131a3043a96531f0f62c6ccd8c_128_0.png)

- 1. If, when this code segment starts, h is 4, j is 2, and x is 9, then when it ends, h is 2.
- 2. If, when this code segment starts, h is 8, j is 9, and x is 12, then when it ends, h is 2.
- 3. If, when this code segment starts, h is 10, j is 13, and x is 14, then when it ends, h is 10.

## MAKING DECISIONS WITH STRUCTURE FIELDS

When you define a structure, and subsequently create objects that are instantiations of the structure, you use the individual structure's fields the same way you use variables of the same type. For example, you can use any numeric structure field in an arithmetic expression, or as part of the conditional test in a selection.
