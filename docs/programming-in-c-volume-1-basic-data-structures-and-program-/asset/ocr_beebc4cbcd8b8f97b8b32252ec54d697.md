mechanism is implemented by break statements in C. Programmers can choose to use break or not based on the logic of the problem. By now, the switch statement model is completed and can handle multiple-branch cases properly.

The syntax of switch statements based on the updated model is shown in Figure 5.27. Break statements can be added if necessary. We put them into square brackets in the grammar description, meaning that they are optional.

![](bbox=[0.1, 0.24, 0.85, 0.38])

Figure 5.27: Syntax of switch statement.

# 5.3.2.4 Execution process of switch statements

The execution process of switch statements is as follows:

+   (1) When executing a switch statement, the expression inside the parentheses that follow is evaluated first. The program looks for a case value, from constant 1 to constant n, in the body of the switch statement that matches.
+   (2) If there is a match, statements between that case and the end of the switch statement are executed, including all the remaining cases and default case.
+   (3) If there is no matching case and a default case exists, statements between default and the end of the switch statement are executed.
+   (4) If there is no matching case and no default case, the program jumps out of the switch statement and executes statements after it.

# Note:

+   (1) Break statement is used to jump out of the switch statement.
+   (2) Constants 1 through n are distinct numerical literals or character literals.
+   (3) Each case branch can comprise multiple statements. {} are optional.
+   (4) Do not omit the default case. In case an exception occurs, namely, the value of the expression does not match any case, the program may crash.
+   (5) The value of the expression after switch can be of any type except floating-point types. Why is this the case?

When we introduced data types, there was a rule on real numbers, which stated that “avoid checking whether two real numbers are equal,” as such comparisons may yield wrong results.