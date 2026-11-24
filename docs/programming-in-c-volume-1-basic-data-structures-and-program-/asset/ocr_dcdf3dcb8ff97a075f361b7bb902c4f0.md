# 5.3.2 Syntax of multiple branch structure

# 5.3.2.1 Multiple branch structure model and grammatical representation

Based on the flowchart above, we can summarize the abstract model framework of multiple branch structures. Note that there is a case for “exceptions” after listing all normal cases. It works as a processing path for exceptions after considering all possible cases. It is designed to make the system complete. Switch statements are introduced to C as an implementation of this model. Syntax of switch statements is shown in Figure 5.24.

![](bbox=[0.103, 0.293, 0.465, 0.503])

```
switch (expression)
{
 case constant1: statement set A;
 case constant2: statement set B;
 ......
 case constantN: statement set N;
 default: statement set N+1;
}
```

Figure 5.24: Multiple branch model and its representation.

A switch statement works as follows: the value of the expression is evaluated and compared with values of constant expressions below. In the case of a match, statements after that constant expression are executed. The remaining comparisons are then skipped and statements in these cases are executed as well. If none of the constants is equal to the value of the expression, statements in the default case are executed.

# 5.3.2.2 Grammar test of switch statements

Mr. Brown wrote a schedule querying program using switch statements and tried to obtain his schedule for Wednesday. However, the result he obtained was as shown in Figure 5.25. In addition to the schedule for Wednesday, the program output schedule for the remaining days of the week as well as a warning. What was wrong with the program?

After checking his program, Mr. Brown found that all printf statements in case 3 and cases below were executed given input 3. Comparing the grammar of switch statements in Figure 5.24 and his flowchart, he realized that the execution process