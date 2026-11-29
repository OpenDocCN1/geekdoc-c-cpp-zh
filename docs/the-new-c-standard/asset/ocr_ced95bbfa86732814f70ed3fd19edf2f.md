| Time step | Thread 1 | Thread 2 |
| :--- | :--- | :--- |
| t=1 | B[1] = A[0] | B[2] = A[1] |
| t=2 | A[1] = C[1] | A[2] = C[2] |

Here the value assigned to B[2] in execution thread 2 at time t=1 is the old value of A[1], before it is updated in execution thread 1 at time t=2. Executing this code in parallel would cause the array element value to be given a value that is incorrect. The correct one not yet having been calculated. Reordering the sequence of assignments removes this anti-dependency:

```
1 for (index = 1; index < 10; index++)
2 {
3 A[index] = C[index];
4 B[index] = A[index-1];
5 }
```

For the output dependent case: Unrolling the loop once, we see the order of execution for the assignment statements is:

| Time step | Operation |
| :--- | :--- |
| t=1 | A[0] = B[1] |
| t=2 | A[1] = C[1] |
| t=3 | A[1] = B[2] |
| t=4 | A[2] = C[2] |

Attempting to perform these two iterations in parallel, we get:

| Time step | Thread 1 | Thread 2 |
| :--- | :--- | :--- |
| t=1 | A[0] = B[1] | A[1] = B[2] |
| t=2 | A[1] = C[1] | A[2] = C[2] |

Here the correct assignment to A[1] in execution thread 2 at time t=1 is overwritten by an assignment in execution thread 2 at time t=2. Executing the code in parallel causes the final value of the array element to be incorrect. Reordering the sequence of assignments removes this output dependency:

```
1 for (index = 1; index < 10; index++)
2 {
3 A[index] = C[index];
4 A[index-1] = B[index];
5 }
```

It is not usually intuitively obvious if a dependency exists between elements of an array in different iterations of a loop. A number of tests based on the mathematics of number theory are known; for instance, in:

```
1 for (index = 5; index < 10; index++)
2 {
3 A[2*index - 1] = C[index];
4 B[index] = A[4*index - 7];
5 }
```

if a dependency exists, there must be values of x and y such that the element accessed in statement S(x) is the same as that in statement S(y). For this to occur the relation 2x - 1 = 4y - 7 must hold. This occurs when x and y equal 3, which is not within the bounds of the loop, so there is no dependency in this case.

Equations such as these, known as Diophantine equations, are usually written with variable terms on the left and the constant value on the right (e.g., 4y - 2x = 6). It is known that a solution to such an equation, in integer values, exists if and only if the greatest common divisor of the constants on the left hand side divides the constant on the right-hand side (which it does in this case). This test, known as the GCD