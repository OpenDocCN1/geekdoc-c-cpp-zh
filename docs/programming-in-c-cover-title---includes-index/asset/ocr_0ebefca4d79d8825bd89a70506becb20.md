```
printf("This is outer case \n");
2. switch(j) { . }
3. case labeled statement-2
   case 2:
   printf("This is outer case 2\n");
```

The execution of the statements starts from the statement with the matched case label. Since case label 1 gets matched with the value of the switch selection expression (i.e. value of j), the execution starts with printf("This is outer case \n"). The execution from this point is carried out till the end of the switch statement. After the execution of the printf statement, statement 2, i.e. the inner switch statement starts execution. The body of the inner switch also consists of three statements:

+   1. Case-labeled statement-1
+      case 3:
+      printf("This is inner case \n");
+   2. break
+   3. Default-labeled statement
+      default:
+      printf("This is inner default case\n");

Since the value of selection expression of the inner switch (i.e. value of j) matches the case label 3, execution starts with printf("This is inner case \n"). Execution from this point would have been carried out till the end of the inner switch statement but after the execution of printf statement break statement is encountered. This break statement terminates the execution of the nearest enclosing switch (i.e. inner switch statement). Hence, the default labeled statement is not executed and the control is immediately transferred to the case labeled statement-2 of the outer switch statement. The statement printf("This is outer case 2\n"); gets executed.

> This illustrates that there can be a switch statement within the body of another switch statement. Hence, switch statements can be nested.

57. Compilation error: "Misplaced continue in function main()"
Explanation:
A continue statement shall appear only in or as a loop body. It cannot appear in or as a switch body. In the given piece of code, continue is placed inside the switch body. This is a violation of the syntactic rule and leads to the compilation error 'Misplaced continue in function main'.

58. Compilation error
Explanation:
Remember the following syntactic rules:
1. case labeled and default labeled statements can appear only inside the switch statement.
2. case label and default label cannot be used with a goto statement. Only identifier labels can be used with the goto statement.
Since there is violation of both the above-mentioned rules, there are compilation errors:
1. 'Default outside of switch in function main' (Due to violation of rule 1)
2. 'Goto statement missing label in function main' (Due to violation of rule 2)