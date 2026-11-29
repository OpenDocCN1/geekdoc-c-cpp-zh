# C++

The C++ behavior is the same as C90.

# Coding Guidelines

Some coding guideline documents recommend that the block associated with both selection and iteration statements always be bracketed with braces (i.e., that it is always a compound statement). When the compound statement contains a single statement the use of braces is redundant and their presence decreases the amount of information visible on a display (the number of available lines is fixed and each brace usually occupies one line). However, experience has shown that in some cases the presence of these braces can:

+   - Provide additional visual cues that can reduce the effort needed, by readers, to comprehend a sequence of statements. However, the presence of these redundant braces reduces the total amount of information immediately visible, to a reader, on a single display (i.e., the amount of source code that can be seen without expending motor effort giving editor commands to change the display contents). The way in which these costs and benefits trade-off against each other is not known.

+   - Help prevent faults being introduced when code is modified (i.e., where a modification results in unintended changes to the syntactic bindings of blocks to statement headers). Experience shows that nested if statements are the most common construct whose modification results in unintended changes to the syntactic bindings of blocks.

In the following example the presence of braces provides both visual cues that the else does not bind to the outer if and additional evidence (its indentation provides counter evidence because it provides an interpretation that the intent is to bind to the outer if that it is intended to bind to the inner if.

```
1 | void f(int i)
2 | {
3 |   if (i > 8)
4 |     if (i < 20)
5 |       i++;
6 |   else
7 |     i--;
8 |   if (i > 8)
9 |   {
10 |     if (i < 20)
11 |       i++;
12 |   else
13 |     i--;
14 |   }
15 | }
```

Blocks occur in a number of statements, is there a worthwhile cost/benefit in guideline recommendation specifying that these blocks always be a compound statement?

The block associated with a switch statement is invariably a compound statement. A guideline recommendation that braces be used is very likely to be redundant in this case. Iteration statements are not as common as selection statements and much less likely to be nested (in other iteration statements) than selection statements (compare Figure 1739.2 and Figure 1763.2), and experience suggests developer comprehension of such constructs is significantly affected by the use of braces. Experience suggests that the nested if statement is the only construct where the benefit of the use of braces is usually greater than the cost.

The statement forming the block associated with either arm of an if statement shall not be an if statement.