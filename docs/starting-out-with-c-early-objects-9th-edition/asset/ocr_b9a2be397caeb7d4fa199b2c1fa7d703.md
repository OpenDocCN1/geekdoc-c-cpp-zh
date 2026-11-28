# Program 14-11 (continued)

```
// Recursively evaluate the two subexpressions
int value1 = prefixExpr(exprStream);
int value2 = prefixExpr(exprStream);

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
}
}
```

# Program Output with Example Input Shown in Bold

Enter prefix expressions to evaluate.
Press enter after each expression,
and press enter on a blank line to quit.

Enter a prefix expression to evaluate: **34[Enter]**
34
Enter a prefix expression to evaluate: **+ 23 5[Enter]**
28
Enter a prefix expression to evaluate: **\* +23 5 2[Enter]**
56
Enter a prefix expression to evaluate:[Enter]

# Review Questions and Exercises

# Fill-in-the-Blank and Short Answer

+   1. What type of recursive function do you think would be more difficult to debug; one that uses direct recursion or one that uses indirect recursion? Why?
+   2. Which repetition approach is less efficient; a loop or a recursive function? Why?
+   3. When should you choose a recursive algorithm over an iterative algorithm?
+   4. The ______ of recursion is the number of times a function calls itself.
+   5. ______ recursion is when a function explicitly calls itself.
+   6. ______ recursion is when function A calls function B, which in turn calls function A.