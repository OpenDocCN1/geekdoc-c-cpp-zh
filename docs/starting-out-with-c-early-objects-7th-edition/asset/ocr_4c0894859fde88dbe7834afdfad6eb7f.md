```
ob = expression.get();
// Recursively evaluate the two subexpressions
int value1 = evaluate(expression1);
int value2 = evaluate(expression2);
// Apply the operator
switch(ch)
{
    case '+': return value1 + value2;
    case '-': return value1 - value2;
    case '*': return value1 * value2;
    case '/': return value1 / value2;
    default: cout << "Bad input expression";
    exit(1);
}
```

**Program Output with Example Input Shown in Bold**
Enter prefix expressions to evaluate.
Press enter after each expression.
and press enter on a blank line to quit.
Enter a prefix expression to evaluate: **34**[Enter]
**34**
Enter a prefix expression to evaluate: **+ 23 5**[Enter]
**28**
Enter a prefix expression to evaluate: **\* +2 35 2**[Enter]
**54**
Enter a prefix expression to evaluate:[Enter]

# Review Questions and Exercises

# Fill-in-the-Blank and Short Answer

+   1. What type of recursive function do you think would be more difficult to debug: one that uses direct recursion, or one that uses indirect recursion?
+   2. Which recursion approach is less efficient: a loop or a recursive function?
+   3. When should you choose a recursive algorithm over an iterative algorithm?
+   4. The number of times a function calls itself is called the _______ of the recursion.
+   5. A function that calls itself is when a function explicitly calls itself.
+   6. A function recursion is when function A calls function B, which in turn calls