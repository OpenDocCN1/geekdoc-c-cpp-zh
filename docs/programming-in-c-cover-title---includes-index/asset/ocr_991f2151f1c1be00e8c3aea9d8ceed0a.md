+   3. The switch selection expression must be of integral type (i.e. integer type or character type).

+   4. The switch body consists of a statement. The statement constituting a switch body can be a null statement, an expression statement, a labeled statement, a flow control statement, a compound statement, etc.

+   5. Generally, a switch body consists of a compound statement, whose constituent statements are case-labeled statements, expression statements, flow control statements and an optional default-labeled statement.

+   6. Case labels of case-labeled statements constituting the body of a switch statement should be unique, i.e. no two case labels should have or evaluate to the same value.

+   7. There can be at most one default labeled statement within the switch body.

+   8. A switch statement is executed as follows:
+   a. The switch selection expression is evaluated.
+   b. The result of evaluation of switch selection expression is compared with the case labels of the case-labeled statements until there is a match or until all the case-labeled statements have been examined.
+   i. If the result of evaluation of switch selection expression is matched with the case label of a case-labeled statement, the execution starts from the matched case-labeled statement, and all the statements after the matched case-labeled statement within the switch body gets executed.
+   ii. If no case label of case-labeled statements within the switch body matches the result of evaluation of switch selection expression, the execution starts with the default-labeled statement, if it is present, and all the statements after the default-labeled statement within the switch body gets executed.
+   iii. If none of the case labels match the result of evaluation of switch selection expression and there is no default-labeled statement present within the switch body, no statement within the switch body will be executed and the execution continues from the statement following the switch statement.

> It is a common misunderstanding that only the matched case-labeled statement or the default-labeled statement (if none of the case labels match) gets executed. In fact, the execution begins with the matched case labeled statement or the default labeled statement, and all the statements after the matched case labeled statement or the default labeled statement within the switch body get executed.

The code snippets in Programs 3-11 to 3-13 clarify the points discussed above.

| Line | Prog 3-11.c | Output window |
|---|---|---|
| 1 | //switch statement | This is case option 1 |
| 2 | #include<stdio.h> | Value of a is 1 |
| 3 | main() | This is case option 2 |
| 4 | { | This is default option |