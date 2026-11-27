using the MATLAB command rank(A), which computes the rank of a given matrix.

Use MATLAB to create four 4 x 5 matrices A, B, C, and D having respective ranks of 1, 2, 3, and 4. Design your matrices so that none of their entries are zero. Compute their rank by (a) using the ref command and (b) using the rank command.

[Hint: Try executing the following sequence of commands and see what happens. This could save you some time!]

```
>> M = [ 1 2 1 5 3
         2 1 1 4 3 ]
>> M(3, :) = 2*M(2, :) + M(1, :)
```

This works because, in MATLAB, M(i,:) represents the ith row of M. [Similarly, M(:,j) represents the jth column.] The equation M(3,:)=2*M(2,:)+ M(1,:) both creates a third row for M and sets it equal to twice the second plus the first row.

(Note: If you choose “nasty” enough coefficients, then you may need to include a tolerance in the rank command in order to get the answer to agree with what you expect. This is done just as with the ref command.)

+   4. For each of the matrices in Exercise 1.65 on page 63, other than (f) and (i), use ref for row reduction the transpose. The MATLAB symbol for the transpose of A is A’. How does the rank of each matrix compare with that of its transpose?

+   5. Let

```
X = [1, 2, -5, 4, 3]', Y = [6, 1, -8, 2, 10]', Z = [-5, 12, -19, 24, 1]'
```

+   (a) Determine which of the vectors U and V is in the span of X, Y, and Z by using ref to solve a system of equations.

```
U = [-5, 23, -41, 46, 8]', V = [22, 0, -22, 0, 34]'
```

+   (b) Imagine as the head of an engineering group that you supervise a computer technician who knows absolutely nothing about linear algebra, other than how to enter matrices and commands into MATLAB. You need to get this technician to do problems similar to part (a). Specifically, you will be giving him or her an initial set of three vectors X, Y, and Z from R^n. You will then provide an additional vector U, and you want the technician to determine whether U is in the span of X, Y, and Z.

Write a brief set of instructions that will tell your technician how to do this job. Be as explicit as possible. Remember that the technician cannot do linear algebra! You must provide instructions on constructing the necessary matrices, telling what to do with them and how to interpret the answers.