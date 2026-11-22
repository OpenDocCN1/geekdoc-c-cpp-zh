# **FIGURE 5.3**
Flowchart for a while Loop

![](bbox=[0.353, 0.113, 0.835, 0.375])

**loop control variable** the variable whose value controls loop repetition

**Syntax of the while Statement** In Fig. 5.2, the variable count_emp is called the loop control variable because its value determines whether the loop body is repeated. The loop control variable count_emp must be (1) initialized, (2) tested, and (3) updated for the loop to execute properly. Each step is summarized next.

+   - Initialization. count_emp is set to an initial value of 0 (initialized to 0) before the while statement is reached.
+   - Testing. count_emp is tested before the start of each loop repetition (called an iteration or a pass).
+   - Updating. count_emp is updated (its value increased by 1) during each iteration.

Similar steps must be performed for every while loop. Without the initialization, the initial test of count_emp is meaningless. The updating step ensures that the program progresses toward the final goal (count_emp >= 7) during each repetition of the loop. If the loop control variable is not updated, the loop will execute “forever.” Such a loop is called an infinite loop.

**infinite loop** a loop that executes forever

```
while Statement

SYNTAX: while ( loop repetition condition )
        statement;

EXAMPLE: /* Display N asterisks. */
         count_star = 0;
         while ( count_star < N ) {
             printf("**");
             count_star = count_star + 1;
         }
(continued)
```