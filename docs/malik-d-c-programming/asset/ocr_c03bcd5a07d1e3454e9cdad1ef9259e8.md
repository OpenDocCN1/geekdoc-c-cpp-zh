| St. in Line | Value of the Variables | Statement and Effect |
| :--- | :--- | :--- |
| 14 | main: num1=10, num2=31, ch=A \n funTwo: x, y=25, w | x++; \n Increment the value of x by 1. Because x is the reference parameter and contains the address of num2, the value of num2 is incremented by 1. |
| 15 | main: num1=10, num2=31, ch=A \n funTwo: x, y=50, w | y = y * 2; \n Multiply the value of y by 2 and store the result in y. |
| 16 | main: num1=10, num2=31, ch=G \n funTwo: x, y=50, w | w = 'G'; \n Store 'G' in w. Because w is the reference parameter and contains the address of ch, the value of ch is updated. |

Line 17 produces the following output:

```
Line 17: Inside funTwo: x = 31, y = 50, and w = G
```

After the statement in Line 17 executes, control goes to Line 8. The memory allocated for the variables of function funTwo is deallocated. The values of the variables of the function main are as shown in Figure 6-13.

![](bbox=[0.195, 0.652, 0.905, 0.785])

The statement in Line 8 produces the following output:

```
Line 8: After funTwo: num1 = 10, num2 = 31, and ch = G
```

After the statement in Line 8 executes, the program terminates.