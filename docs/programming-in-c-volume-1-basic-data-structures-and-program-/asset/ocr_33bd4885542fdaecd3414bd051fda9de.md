| 1 | S*T > S | 1 | 2 | 6 | 24 | 120 |
|---|---|---|---|---|---|---|
| 2 | T+1 > T | 2 | 3 | 4 | 5 | 6 |
| 3 | T <= 5 | / | T | T | T | F |

![](bbox=[0.15, 0.08, 0.35, 0.3])

> > What if we want to compute 10!?
> > How about factorials of other integers?
> > Can the algorithm correctly compute 11!?

Figure 2.33: Analysis of the n! flow.

In the first column, S and T have initial values 1 and 2. Step 3 has not been executed, so the cell is left blank. Step 1 gets executed, the value of S becomes S times T, namely, 2. Step 2 is executed next and T becomes 3 after increasing by 1. T is then checked in step 3. 3 is less than 5, so the loop condition holds true and the flow goes to branch "True." Consequently, step 1 is executed again and S is 2 * 3 = 6. T increases to 4 in step 2. The loop condition is met again, so steps 1, 2, and 3 are executed once again until T is larger than 5 and the flow ends.

This is the algorithm of computing 5!, but computing 5! is not our ultimate goal. To make the algorithm universal, we need to tackle some other challenges.

# 2.5.1.7 Testing

+   (1) What if we want to compute 10!? We can change the condition in step 3 to T <= 10.

+   (2) How about factorials of other integers? We can modify the condition in step 3 to T <= n, where the value of n is obtained from keyboard input.

+   (3) Can the algorithm correctly compute 1!? When step 3 is executed, T = 3 and n = 1. The program ends because T is larger than n. The value of S is thus 2, which is incorrect. To correct our result, we can change the initial value of T from 2 to 1. The refined flow, shown in Figure 2.34, has an input of n and changes initial value of T.

+   (4) What if the user inputs invalid data, n = -1, for instance? In this case, the loop will be executed once and the result will be S = 1, which is once again wrong.