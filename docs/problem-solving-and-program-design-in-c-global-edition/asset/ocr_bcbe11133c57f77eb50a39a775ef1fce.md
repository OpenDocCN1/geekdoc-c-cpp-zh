The braces will force the else to be associated with the correct if. Also enclose in braces a compound statement used as a true task or false task. If the braces are missing, only the first statement will be considered part of the task. This can lead to a syntax error if the braces are omitted from the true task of a double-alternative if. Leaving out the braces on the false task of a double-alternative if or on the true task of a single-alternative if will not usually generate a syntax error; the omission will simply lead to incorrect results. In the example that follows, the braces around the true task are missing. The compiler assumes that the semicolon at the end of the assignment statement terminates the if statement.

```
if (x > 0)
    sum = sum + x;
    printf("Greater than zero\n");
else
    printf("Less than or equal to zero\n");
```

The compiler may generate an unexpected symbol syntax error when it reaches the reserved word else.

When writing a nested if statement, try to select the conditions so that you can use the multiple-alternative format shown in Section 4.7. When possible, the logic should be constructed so each intermediate condition falls on the false branch of the previous decision. If more than one condition can be true at the same time, place the most restrictive condition first.

Remember that the C compiler matches each else with the closest unmatched if. If you are not careful, you may get a pairing that is different from what you expect. This may not cause a syntax error, but it will affect the outcome.

In switch statements, make sure the controlling expression and case labels are of the same permitted type (int or char but not a string or type double). Remember to include a default case; otherwise the entire body of the switch statement will be skipped if the controlling expression value is not listed in any of the case labels.

Don't forget that the body of the switch statement is a single compound statement, enclosed in one set of braces. However, the statements of each alternative within the switch are not enclosed in braces; instead, each alternative is ended by a break statement. If you omit a break statement, your program “falls through” and executes the statements for the next case.

# Chapter Review

+   1. Use control structures to control the flow of statement execution in a program. The compound statement is a control structure for sequential execution.
+   2. Use selection control structures to represent decisions in an algorithm and use pseudocode to write them in algorithms. Use the if statement or switch statement to code decision steps in C.