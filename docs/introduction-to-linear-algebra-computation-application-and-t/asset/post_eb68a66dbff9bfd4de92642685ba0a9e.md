
Hence, the body of the next tableau will be

```
\(\begin{bmatrix} 1 & -1/2 & 0 \\ 0 & 1/2 & 0 \\ 0 & -1/2 & 1 \end{bmatrix} \begin{bmatrix} 1 & 1 & 1 & 0 & 0 & | & 12 \\ 1 & 2 & 0 & 1 & 0 & | & 20 \\ 2 & 1 & 0 & 0 & 1 & | & 20 \end{bmatrix} = \begin{bmatrix} 1/2 & 0 & 1 & -1/2 & 0 & | & 2 \\ 1/2 & 1 & 0 & 1/2 & 0 & | & 10 \\ 3/2 & 0 & 0 & -1/2 & 1 & | & 10 \end{bmatrix} .\)
```

Now add all the annotations to get

```
\(\begin{bmatrix} & 2 & 3 & 0 & 0 & 0 \\ & x & y & u & v & w \\ 0 & u & 1/2 & 0 & 1 & -1/2 & 0 & 2 \\ 3 & y & 1/2 & 1 & 0 & 1/2 & 0 & 10 \\ 0 & w & 3/2 & 0 & 0 & -1/2 & 1 & 10 \end{bmatrix} .\)
```

As in the previous example, we dot the column of values next to the pivot variables with each column in the tableau and subtract the values above the variable columns to get

```
\(\begin{bmatrix} & 2 & 3 & 0 & 0 & 0 \\ & x & y & u & v & w \\ 0 & u & 1/2 & 0 & 1 & -1/2 & 0 & 2 \\ 3 & y & 1/2 & 1 & 0 & 1/2 & 0 & 10 \\ 0 & w & 3/2 & 0 & 0 & -1/2 & 1 & 10 \\ & -1/2 & 0 & 0 & 3/2 & 0 & 30 \end{bmatrix} .\)
```

We are now at the next tableau, so we begin the process again. Determine entering and departing variables as usual which in this case are x and u, respectively. Hence, the next set of pivot variables will be x,y,w (in order). Then

\(D = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 0 \\ 2 & 1 & 1 \end{bmatrix} , \text{ and one can compute } D^{-1} = \begin{bmatrix} 2 & -1 & 0 \\ -1 & 1 & 0 \\ -3 & 1 & 1 \end{bmatrix}\)

Hence, the body of the next tableau will be

[ 2 -1 0 ] [ 1 1 1 0 0 | 12 ] [ 1 0 2 -1 0 | 4 ]
[ -1 1 0 ] [ 1 2 0 1 0 | 20 ] = [ 0 1 -1 1 0 | 8 ] .
[ -3 1 1 ] [ 2 1 0 0 1 | 20 ] [ 0 0 -3 1 1 | 4 ]

Now add all the annotations to get

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| 2 x | 1 | 0 | 2 | -1 | 0 | 4 |
| 3 y | 0 | 1 | -1 | 1 | 0 | 8 |
| 0 w | 0 | 0 | -3 | 1 | 1 | 4 |

Now, dot the column of values next to the pivot variables with each column in the tableau and subtract the values above the variable columns to get

| | x | y | u | v | w | |
|---|---|---|---|---|---|---|
| 2 x | 1 | 0 | 2 | -1 | 0 | 4 |
| 3 y | 0 | 1 | -1 | 1 | 0 | 8 |
| 0 w | 0 | 0 | -3 | 1 | 1 | 4 |
| | 0 | 0 | 1 | 1 | 0 | 32 |

As before in section 2.4, the optimal criterion is now satisfied with the optimal solution being z = 32 with x = 4 and y = 8.

## EXERCISES

- 1. Redo Exercise 2 in Section 2.4 using the new method presented in this section.
- 2. Redo Exercise 2a in Section 2.4 using the new method presented in this section.
- 3. Redo Exercise 2b in Section 2.4 using the new method presented in this section.
- 4. Redo Exercise 3 in Section 2.4 using the new method presented in this section.
- 5. Redo Exercise 3b in Section 2.4 using the new method presented in this section.

## Project for 2.7:

The following is an example of a well known linear programming problem called the Maximal Flow Problem:

Consider the following diagram called a network:

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_103_0.png)

View the diagram as representing the flow of material through a grid of points; these circles are called nodes and the connections are called arcs which we will represent by (i, j). The material traversing the grid might be water, oil, electricity, etc. The node labeled by 1 is called the source since all material flows from it, and the node labeled by 9 is called the sink since all material flows towards it. Each node connection has a direction and a capacity, where the capacity represents the maximal amount of material which that line can carry.

Let x_ij (i != j and i, j = 1, ..., 9) be the unknown representing the amount of material we decide to let flow across the corresponding arc (i, j) (which we will make to be zero if there should be no connection between i and j). Let c_ij (i != j and i, j = 1, ..., 9) represent the capacity of the arc (i, j) (which again we will make to be zero if there should be no connection between i and j). We wish to maximize the flow of material across the grid from the source to the sink subject to certain constraints. One constraint is implicit in the problem, namely that the amount of flow across an arc cannot exceed the capacity of the arc. The second constraint will be that the amount of flow of material into a node must equal the amount flowing out of that node; in other words material is not allowed to collect at any node.

- 1. What is the flow function which we wish to maximize?

- 2. Write out the constraints for this linear programming problem and solve using a computer software package.

## 2.8 HOMOGENEOUS/NON-HOMOGENEOUS SYSTEMS AND RANK

In this section, we distinguish two kinds of linear systems of equations. There is a natural division of linear systems of equations into two types: homogeneous and non-homogeneous.

### Definition 2.15

A **homogeneous** linear system of equations has the form $AX = 0$, where $0$ is a column of zeros. A **non-homogeneous** linear system of equations has the form $AX = B$, where $B \neq 0$, _i.e._ $B$ is a column with nonzero entries.

### Example 2.33

The linear system below is homogeneous.

\(\begin{cases} 2x_1 + x_2 - x_3 = 0 \\ x_1 - 3x_2 + x_3 = 0 \\ -3x_1 + x_2 + x_3 = 0 \end{cases}\)

The linear system below is non-homogeneous.

\(\begin{cases} 2x_1 + x_2 - x_3 = -1 \\ x_1 - 3x_2 + x_3 = 0 \\ -3x_1 + x_2 + x_3 = 6 \end{cases}\)

We remark that any homogeneous linear system has at least one solution, namely $X = 0$ called the **trivial** solution. Some results can be proved at this point.

### Theorem 2.14

For a square matrix $A$ the following are equivalent:

- i. $A$ is invertible.
- ii. $A$ is equivalent to $I$.
- iii. The linear system $AX = B$ has a unique solution for any $B \in \mathbb{R}^n$.
- iv. $A$ is a product of elementary matrices.
- v. The linear system $AX = 0$ has only the trivial solution.

### Proof 2.16

Part iii certainly implies part v. To complete the proof, we show that part v implies part ii. If $AX = 0$ has only the trivial solution, then it must be the case that the augmented matrix $[A|0]$ reduces to $[I|0]$, and so $A$ is equivalent to $I$. $\square$

### Theorem 2.15

Given a linear system $AX = B$ which has at least one solution, the solution set has the form

\(\{X_p + X_h : \text{ for any } X_h \text{ a solution to the homogeneous system } AX = 0\}.\)

where $X_p$ is one of the solutions to $AX = B$ (called a **particular** solution).

### Proof 2.17

First note that for any \(X_h\) a solution to \(AX = 0\), \(X_p + X_h\) is indeed a solution to \(AX = B\), since
\(A(X_p + X_h) = AX_p + AX_h = B + 0 = B.\)
Second, if \(X_0\) is a solution to \(AX = B\), then \(X_0 - X_p\) is a solution to \(AX = 0\), since
\(A(X_0 - X_p) = AX_0 - AX_p = B - B = 0.\)
Hence, \(X_0 = (X_0 - X_p) + X_p\) where \(X_h = X_0 - X_p\) is a solution to \(AX = 0\). \(\square\)

### Example 2.34

In a previous example, we found the solution set to
\(\begin{cases} 2x - 8y + z = 5 \\ x - 4y + 2z = 0 \end{cases} \text{ is } \{ [4y + 10/3, y, -5/3] : y \in F \}.\)
Now notice that \([4y + 10/3, y, -5/3] = [10/3, 0, -5/3] + [4y, y, 0] = X_p + X_h\) as in the theorem above.

A consequence of the theorem above is the following:

### Theorem 2.16

For \(A \in M_{mn}\), the following are equivalent:
i. \(AX = 0\) has only the trivial solution.
ii. \(AX = B\) has at most one solution, for any \(B \in \mathbb{R}^m\).

### Proof 2.18

First, assuming that \(AX = 0\) has only the trivial solution, we show that \(AX = B\) has at most one solution, for any \(B \in \mathbb{R}^m\). Suppose that \(AX = B\) has a solution, say \(X_p\). Then, by Theorem 2.15, the solution set of \(AX = B\) has the form \(\{ X_p + 0 \} = \{ X_p \}\), where \(X_p\) is a solution to \(AX = B\). Hence, \(AX = B\) has exactly one solution.
Now we assume \(AX = B\) has at most one solution, for any \(B \in \mathbb{R}^m\) and show that \(AX = 0\) has only the trivial solution. Since \(AX = B\) has at most one solution, for any \(B \in \mathbb{R}^m\), in particular, \(AX = 0\) has at most one solution. Now, since \(X = 0\) is always a solution to \(AX = 0\), we conclude that \(AX = 0\) has only the trivial solution. \(\square\)

### Definition 2.16

Let A be any matrix and R its corresponding reduced row-echelon form. The **rank** A, written rk(A), is the number of non-zero rows in R.

### Example 2.35

One can show that if
\(A = \begin{bmatrix} 1 & 1 & -1 & 0 \\ 2 & -4 & 3 & 1 \\ 3 & 15 & -13 & -2 \end{bmatrix}, \text{ then } R = \begin{bmatrix} 1 & 0 & -1/6 & 1/6 \\ 0 & 1 & -5/6 & -1/6 \\ 0 & 0 & 0 & 0 \end{bmatrix}.\)
