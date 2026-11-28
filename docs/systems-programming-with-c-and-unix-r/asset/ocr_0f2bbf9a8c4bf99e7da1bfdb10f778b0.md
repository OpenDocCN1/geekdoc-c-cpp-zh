```
int i,n;
n=0;
for (i=1; i<=4; i++)
    n+=i;
```

The memory map for this code could be written as follows:

| Label | Address | Value |
|---|---|---|
| i | 400-403 | 1 2 3 4 5 |
| n | 404-407 | 0 1 2 3 4 10 |

Note that the final value of i in the memory map is 5, which is 1 beyond the loop bounds. This is because the loop is not terminated until the tested condition i<=4 is false, which is when i=5. This is a common programming mistake (recognizing the value of a loop counter after the loop terminates) that can be caught by working through code using a memory map.

The memory map can point out another common programming mistake. Consider the following code, which is intended to compute the sum of the first five even integers:

```
int i,sum;
for (i=1; i<=10; i++)
    if (i%2 == 0)
        sum=sum+i;
```

Have you spotted the coding error? Through a partial execution of the program, the memory map could be written as follows:

| Label | Address | Value |
|---|---|---|
| i | 400-403 | 1 2 |
| sum | 404-407 | ? |

In the first iteration, i=1, i/2 is equal to 1, and so the if statement fails. In the second iteration, i=2, i/2 is equal to 0, and so the if statement is true. The program now comes to the line that adds i to sum. However, sum has not previously been given a value. What is its current value? The answer is that the value is unknown. Every variable always has a value. There is no such thing as a "blank" variable; the wires storing the bits for the variable must have either high