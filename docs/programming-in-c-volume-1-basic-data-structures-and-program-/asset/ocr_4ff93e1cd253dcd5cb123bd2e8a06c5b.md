# Case study 2 "Partial sum", jumping inside a loop
Type in 10 integers, compute the sum of positive integers among them.

# [Analysis]

Suppose we read the input into x, store the sum in sum and use i as the counter. After determining the three key elements, it is not hard to obtain the processing flow shown in Figure 5.83. With respect to the restriction counter i < 10, we check whether input integer x is positive: if it is, we add it to sum; otherwise, we skip this iteration of the loop body, add 1 to the counter and enter the next iteration.

If we implement this flow using a for loop, it is clear that the flow should jump to "loop increment" when n < 0, which is a jump within the loop. How do we write such jumps in for loops?

| Initial value | i=0 |
| Execution condition | i<10 |
| Increment | i++ |

![](bbox=[0.172, 0.315, 0.891, 0.505])

Figure 5.83: Processing flow of partial sum problem.

# 5.9.1.2 Early termination mechanism of loops

In the problems above, it was necessary to terminate the loop in advance during processing. The difference was that we jumped out of the loop in one case, whereas we terminated the current iteration and entered the next in the other case.

In response to the needs of jumping when dealing with problems in practice, C provides two statements for early termination of loops: break statement and continue statement as shown in Figure 5.84. The break statement must be used in loops or switch statements to jump out of the loop or switch structure. The continue statement must be used in loop statements to terminate the current iteration of the

| Statement | Use case | Role |
|---|---|---|
| break | Loop statements | Jump out of loop |
| | switch statement | Jump out of switch structure |
| continue | Loop statements | End current iteration |

Figure 5.84: Two statements for early termination of loops.