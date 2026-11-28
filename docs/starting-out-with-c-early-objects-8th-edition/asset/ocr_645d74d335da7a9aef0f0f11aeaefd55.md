# Program 3-5 (continued)

```
16
17 // Compute and display the decimal value
18 cout << "The decimal value is "<< (numerator / denominator) << endl;
19 return 0;
20 }
```

# Program Output with Example Input Shown in Bold

This program shows the decimal value of a fraction.
Enter the numerator: 3[Enter]
Enter the denominator: 16[Enter]
The decimal value is 0.1875

The cout object can display the value of any legal expression in C++. In Program 3-5 the value of the expression numerator / denominator is displayed.

> NOTE: The Program 3-5 example input shows the user entering 3 and 16. Because these values are assigned to double variables, they are stored as 3.0 and 16.0.

# Operator Precedence

It is possible to build mathematical expressions with several operators. The following statement assigns the sum of 17, x, 21, and y to the variable answer.

```
answer = 17 + x + 21 + y;
```

Some expressions are not that straightforward, however. Consider the following statement:

```
outcome = 12 + 6 / 3;
```

What value will be stored in outcome? It could be assigned either 6 or 14, depending on whether the addition operation or the division operation takes place first. The answer is 14 because the division operator has higher precedence than the addition operator. This is exactly the same as the operator precedence found in algebra.

Mathematical expressions are evaluated from left to right. However, when there are two operators and one has higher precedence than the other, it is done first. Multiplication and division have higher precedence than addition and subtraction, so the example statement works like this:

+   - First, 6 is divided by 3, yielding a result of 2.
+   - Then, 12 is added to 2, yielding a result of 14.
+   - Finally, 14 is stored in the outcome variable.