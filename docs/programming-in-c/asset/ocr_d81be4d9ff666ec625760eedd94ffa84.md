# RELATIONAL AND LOGICAL OPERATORS

# Relational Operators

Two variables of the same type may have a relationship between them. They can be equal or unequal, i.e., one may be greater or less than the other. We can check this by using relational operators. While checking, the outcome may be true or false.

For instance, if a=5 and b=6;

+   - a equals b is false
+   - a greater than b is false
+   - a greater than or equal to b is false
+   - a less than b is true
+   - a less than or equal to b is true.

It is of interest to note how C recognizes true and false. Any non-zero value is recognized to be true and zero is considered false. Some more examples of true and false are given below:

+   - True
+   - 1, 35, -7, 3.14
+   - False
+   - 0

Any two variables or constants or expressions can be compared using relational operators. Table 5.1 gives the relational operators available in C.

Note: a, b are variables or constants or expressions.

# Table 5.1 Relational operators

| Operator | Example | Read as |
| :--- | :--- | :--- |
| < less than | a<b | Is a < b |
| > greater than | a>b | Is a>b |
| <= less than or equal to | a<=b | Is a <= or = b |
| >= greater than or equal to | a>=b | Is a > or =b |
| == equal to | a==b | Is a equal to b |
| != not equal to | a!=b | Is a not equal to b |

Notice that for checking equality, two 'equal to' signs are used, which is different in some other programming languages. Note that in C, the statement a=b; assigns the value of b to a. For instance, if b=5, then a is also assigned the value of 5. The statement a==b; checks whether a is equal to b or not. If they are equal, the output will be true; otherwise it will be false.

These operators help in finding the relation between two variables or expressions.

We check one of the following between LHS and RHS: