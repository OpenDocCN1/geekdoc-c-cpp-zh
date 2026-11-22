INTERPRETATION: The loop repetition condition (a condition to control the loop process) is tested; if it is true, the statement (loop body) is executed, and the loop repetition condition is retested. The statement is repeated as long as (while) the loop repetition condition is true. When this condition is tested and found to be false, the while loop is exited and the next program statement after the while statement is executed. Note: If loop repetition condition evaluates to false the first time it is tested, statement is not executed.

# EXERCISES FOR SECTION 5.2

# Self-Check

+   1. Predict the output of this program fragment:
+   
+   ```c
+   i = 0;
+   while (i <= 5) {
+       printf("%3d %3d\n", i, 10 - i);
+       i = i + 1;
+   }
+   ```

+   2. What is displayed by this program fragment for an input of 8?
+   
+   ```c
+   scanf("%d", &n);
+   ev = 0;
+   while (ev < n) {
+       printf("%3d\n", ev);
+       ev = ev + 2;
+   }
+   printf("\n");
+   ```

# Programming

+   1. Write a program fragment that produces this output:
+   
+   ```
+   0   1
+   1   2
+   2   4
+   3   8
+   4   16
+   5   32
+   6   64
+   ```