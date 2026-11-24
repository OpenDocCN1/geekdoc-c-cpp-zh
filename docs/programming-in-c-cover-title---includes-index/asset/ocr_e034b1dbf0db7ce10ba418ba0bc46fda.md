| A compound statement terminated with a semicolon | is interpreted as | two statements, i.e. a compound statement followed by a null statement |
| :--- | :--- | :--- |
| { int variable=0; variable=variable*2; variable+=5; } | Equivalent to | { int variable=0; variable=variable*2; variable+=5; } ; |

# Figure 3.3.2 | Interpretation of a compound statement terminated with a semicolon

# 3.3.3.3 Labeled Statements

Labeled statements are rarely used in isolation. They have practical significance only when they are used in conjunction with branching statements. In the following sub-sections, the syntax of labeled statements is described. Their practical application will be discussed along with the branching statements." Labeled statements are of three types:

+   1. Identifier-labeled statements
+   2. Case-labeled statements
+   3. Default-labeled statements

Practically, an identifier-labeled statement is used in conjunction with a goto* statement.

![](bbox=[0.06, 0.46, 0.12, 0.5])

Case-labeled and default-labeled statements are useful only when they are used in conjunction with a switch†† statement.

# 3.3.3.3.1 Identifier-labeled Statements

The general form of an identifier-labeled statement is:

```
identifier: statement
```

The important points about identifier-labeled statements are listed below:

+   1. The identifier used in an identifier-labeled statement is called a label name. For example, in the following identifier-labeled statement, lab is the label name:

```
lab: printf ("Labeled statement");
```

+   2. Unlike other identifiers, i.e. variable names, function names, etc., label names are not explicitly declared by using declaration statements. They are not explicitly declared because:

+   a. There is no type associated with them.
+   b. No operation is allowed on them. Unlike other identifiers, they cannot be used as an operand in an expression.

+   3. Label names are implicitly (i.e. automatically) declared by their syntactic appearance, i.e. an identifier followed by a colon and a statement is implicitly treated as a label name.

+   4. The statement after the label name in an identifier-labeled statement can be any statement, even some another labeled statement. For example, the following statement is an identifier-labeled statement whose constituent statement is another identifier-labeled statement.