moving down to the end. In contrast, as described next, selection and repetition empower programmers to develop algorithms that are much more complex and efficient.

# 11.5.1 SELECTION STRUCTURES

Selection in VBA makes use of various If commands that depend on the evaluation of a logical expression. Logical expressions can take various forms that evaluate True or False. These include

+   - logical/Boolean variable
+   - relational expression involving relational operators, >, <, <=, >=, <>
+   - logical expression involving a logical operator:
+     - Not logical negation
+     - And both True for the result to be True
+     - Or either True for the result to be True
+     - XOr one or the other is True (but not both) for the Result to be True
+     - Eqv both True or both False for the result to be True
+     - Imp logical implication, compares two logical expressions (rarely used)

The first, and simplest structure is the one-way If, also called an If-Then. The standard syntax is

```
If condition Then
.
.
code
.
.
.
End If
continue here if condition is False
```

If the logical condition is true, one or more lines of code are executed. If it is false, nothing happens, and the program moves directly to the statement following the End If. A simple example that sometimes occurs in calculations is to square a quantity and maintain the sign of the quantity in the result. This is shown in Figure 11.15.

![](bbox=[0.13, 0.79, 0.87, 0.89])

# FIGURE 11.15 The standard one-way If structure.