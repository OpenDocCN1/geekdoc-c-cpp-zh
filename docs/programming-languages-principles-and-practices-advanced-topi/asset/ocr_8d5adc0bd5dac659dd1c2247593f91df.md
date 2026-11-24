The principal way a variable changes its value is through the **assignment** statement x = e, where x is a variable name and e is an expression. The semantics of this statement are that e is evaluated to a value, which is then copied into the location of x. If e is a variable name, say y, then the assignment (in C syntax):

```
x = y
```

can be viewed as shown in Figure 7.37, with the double arrow indicating copying.

![](bbox=[0.34, 0.26, 0.66, 0.37])

# Figure 7.37 Assignment with copying of values

Since a variable has both a location and a value stored at that location, it is important to distinguish clearly between the two. However, this distinction is obscured in the assignment statement, in which y on the right-hand side stands for the value of y and x on the left-hand side stands for the location of x. For this reason, the value stored in the location of a variable is sometimes called its **r-value** (for right-hand side value), while the location of a variable is its **l-value** (for left-hand side value). A few languages make this distinction explicit. ML is one modern language that does so. For example, in ML, variables are explicitly thought of as locations, or references to values. If x is an integer variable in ML, then its type is "reference to integer," and to obtain its value we must write !x, which dereferences x to produce its value. Thus, to increment x we must write in ML:

```
x := !x + 1;
```

and the assignment of the value of the variable y to x would be written in ML as:

```
x := !y;
```

In C, in addition to the standard automatic dereferencing of l-values to r-values, there is an explicit **address of operator** & that turns a reference into a pointer. This allows the address of a variable to be explicitly fetched as a pointer (which can then be dereferenced using the standard * operator on pointers). Thus, given the C declaration

```
int x;
```

&x is a pointer to x (the “address” of x) and *&x is again x itself (both as an l-value and an r-value; see Exercise 7.24). Also, C allows the mixing of expressions with assignments, where both the r-value and l-value of a variable are involved. Thus, to increment the integer x by 1, one can write either x = x + 1 or x += 1 (indicating that x is both added to 1 and reassigned). The mixing of r-values, l-values, and pointers in C can lead to confusing and unsafe situations. For example,

```
x + 1 = 2;
```