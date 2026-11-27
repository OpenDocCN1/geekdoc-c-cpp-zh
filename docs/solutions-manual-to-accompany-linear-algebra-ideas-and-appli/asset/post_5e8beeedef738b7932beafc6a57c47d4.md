
1.3.3 Let \( S \) and \( \mathcal{T} \) be subspaces of some vector space \( \mathcal{V} \). By \( S + \mathcal{T} \) we mean the set of all vectors of the form \( X + Y \), where \( X \in S \) and \( Y \in \mathcal{T} \). Prove that \( S + \mathcal{T} \) is a subspace of \( \mathcal{V} \).

### 1.4.1 Computer Projects

MATLAB is very good at matrix multiplication. For example,

```
>> A = [ 1 2 1 3
-5 7 2 2
13 4 4 3 ]
```

```
A =
1 2 1 3
-5 7 2 2
13 4 4 3
```

```
>> X = [1;3 ; -2;4]
```

```
X =
1
3
-2
4
```

```
>> B = A * X
```

```
B =
17
20
29
```

- 1. Check the value of \( AX \) computed above by asking MATLAB to compute \( A_1 + 3A_2 - 2A_3 + 4A_4 \), where \( A_i \) is the \( i \)th column of \( A \). [Recall that MATLAB for \( A_i \) is A(:,i).]

- 2. For the matrices \( A \) and \( B \) above, find the general solution to the system \( AX = B \) using rref. Express your solution in parametric form. For which value of the parameter do you obtain \( X \)?
- [Note: A neat way of producing the augmented matrix is to enter C=[A,B].]

- 3. Here is another way to find the general solution to the system in Exercise 2. Try this (with \( X \) as before):

```
>> format short
>> Z=null(A)
>> A*(X+20*Z)
```

What the function null does is find a spanning vector for the nullspace. This example demonstrates the translation theorem in that it shows that the general solution is any one solution plus the nullspace. There is a catch though; null only gives approximate answers. To see this, try

```
>> format long
>> A*Z
```

The term 1.0e-15 means that the given vector should be multiplied by 10^-15. Small, but not 0.

- 4. Let

\( A = \begin{bmatrix} 17 & -6 & 13 & 27 & 64 & 19 \\ 4 & -6 & -33 & 25 & 7 & 9 \\ 55 & -24 & 6 & 106 & 199 & 66 \\ 89 & -36 & 32 & 160 & 327 & 104 \end{bmatrix} \), \( B = \begin{bmatrix} 17 \\ 4 \\ 55 \\ 89 \end{bmatrix} \)

- (a) Compute the rank of A. How many nonpivot variables does the system AX = 0 have?

- (b) How many spanning vectors does the nullspace for A have?

- (c) Use the W=null(A) command to find a spanning set for the nullspace of A. (The columns of W are the desired spanning set.)

- (d) Find (by inspection) a vector X0 such that AX0 = B.

- (e) Let the columns of W be denoted by W_1. Check that X0 + 2W_1 - 3W_2 + 7W_3 - 9W_4 is, at least approximately, a solution to AX = B.

- (f) I claim that the general solution to AX = B is X0 + WY, where Y ∈ R^4. Explain.

- (g) Use rref to find a spanning set for the nullspace of A by solving AX = 0. Your answer will appear to be totally different from the answer that null gives. Demonstrate that the two answers are really equivalent by showing that the second column of W is a linear combination of the spanning elements and that your third spanning element is a linear combination of the columns of W. [Note: You may need to use rref([A,B],tol), where the tolerance tol is larger than the default value. Try to use the smallest possible tolerance.]

## CHAPTER SUMMARY

The central topic of this chapter is systems of linear equations, which we solved using Gaussian elimination (Section 1.3). Specifically, we used elementary row operations to reduce the augmented matrix for the system until either echelon form or reduced echelon form was obtained. The variables corresponding to the corners of the steps in the echelon form are the pivot variables and the nonpivot variables are free variables. We obtain the general solution by expressing the pivot variables in terms of the free variables yielding the parametric form of the solution as well as the more unknown theorem, which states that at least n equations are required to uniquely determine n unknowns.

In Section 1.4 we expressed linear systems in terms of matrix multiplication as AX = B, where A is the coefficient matrix for the system and B is the matrix of constants. We proved that AX = B is solvable if and only if B belongs to the span of the columns of A (column space of A). (In general the span of a set of vectors is the set of all their linear combinations.) The translation theorem says that the general solution to AX = B is obtained by translating the nullspace of A, which is the solution space to the equation AX = 0, by any vector T that satisfies AT = B.

It is important that both the column space and nullspace are subspaces of R^k for appropriate k. Algebraically, this means that they are closed under linear combinations. Geometrically, this means that we may think of them as higher dimensional analogues of lines and planes through the origin. Since subspaces of vector spaces are themselves vector spaces, the nullspace and column space are vector spaces. This will allow us to use the theory that we develop in Chapter 2 to study these spaces.

Another fundamental concept was rank. The rank of a system of linear equations is number of equations left after eliminating linearly dependent equations, one at a time, until a linearly independent system is obtained. It is a fundamental result (to be proved in Chapter 2) that the rank is independent of which equations were kept and which were eliminated. In fact, the rank is the number of nonzero rows of the reduced form of the augmented matrix.

The concept of rank is based on the concept of linear independence. A system of equations is linearly dependent if one row of the augmented matrix is a linear combination of the other rows. In general, a set of elements from some vector space is linearly dependent if one of the elements is a linear combination of other elements from the same set.

By a vector space, we mean any set of elements that can be added and multiplied by scalars so as to satisfy the vector space properties from Section 1.1. Examples of vector spaces include the space M(m,n) of m x n matrices, function spaces such as T(R) and C^infinity(R), nullspaces, and column spaces. The significance of the concept of vector space is that anything we prove using only the vector space properties will automatically be true for any vector space. In particular, it will apply to nullspaces, column spaces, function spaces, as well as m x n matrices. We will see more examples of vector spaces later.

## LINEAR INDEPENDENCE AND DIMENSION

### 2.1 THE TEST FOR LINEAR INDEPENDENCE

One important application of the Gaussian technique in linear algebra is deciding whether a given set of elements of M(m,n) is linearly independent. In principle, this task could be quite tedious. For example, to show that {A1,A2,A3} is linearly independent, we must show that:

- 1. A1 is not a linear combination of A2 and A3.
- 2. A2 is not a linear combination of A1 and A3.
- 3. A3 is not a linear combination of A1 and A2.

Fortunately, this can all be checked in a single step. Let S = {A1,A2,A3} be a set of three linearly dependent matrices. Suppose

A1 = d2A2 + d3A3

We may write this as

0 = (-1)A1 + d2A2 + d3A3

Thus, there are constants x1, x2, and x3 with x1 ≠ 0 such that

0 = x1A1 + x2A2 + x3A3

On the other hand, suppose we did not know that $S$ is linearly dependent, but we did have constants $x_1, x_2,$ and $x_3$ with $x_1 \neq 0$ such that

$$\mathbf{0} = x_1 A_1 + x_2 A_2 + x_3 A_3$$

Then, we may write

$$-x_1 A_1 = x_2 A_2 + x_3 A_3$$

Hence,

$$A_1 = \left( \frac{-x_2}{x_1} \right) A_2 + \left( \frac{-x_3}{x_1} \right) A_3$$

Thus, $A_1$ is a combination of $A_2$ and $A_3$. If $x_2 \neq 0$, then $A_2$ would be a combination of $A_1$ and $A_3$. If $x_3 \neq 0$, then $A_3$ would be a combination of $A_1$ and $A_2$. As long as one of the $x_i \neq 0$, then one of the $A_i$'s is a combination of the others, making $S$ linearly dependent.

The same reasoning, applied to $n$ elements instead of three, proves the following theorem, which is called the "test for linear independence." This property is taken as the definition of linear independence in many linear algebra texts. Notice that in the calculations above, we never explicitly used the fact that we were dealing with matrices; we only used the vector space properties (properties (+-) on page 12). Hence, we state our result as a vector space theorem.

**Theorem 2.1** (Test for Independence). _Let_ $S = \{A_1, A_2, \dots, A_n\}$ _be a set of n elements of a vector space_ $\mathcal{V}$. _Consider the equation_

$$x_1 A_1 + \cdots + x_n A_n = \mathbf{0}$$ (2.1)

If the only solution to this equation is $x_1 = x_2 = \cdots = x_n = 0$, then $S$ is linearly independent.

On the other hand, if there is a solution to equation (2.1) with $x_k \neq 0$ for some $k$, then $S$ is linearly dependent and $A_k$ is a linear combination of the set of $A_j$ with $j \neq k$.

_Proof._ Suppose first that we are given

$$x_1 A_1 + \cdots + x_n A_n = \mathbf{0}$$

with $x_k \neq 0$. Then

$$x_1 A_1 + \cdots + x_{k-1} A_{k-1} + x_{k+1} A_{k+1} + \cdots + x_n A_n = -x_k A_k$$ $$
-\frac{x_1}{x_k} A_1 - \cdots - \frac{x_{k-1}}{x_k} A_{k-1} - \frac{x_{k+1}}{x_k} A_{k+1} - \cdots - \frac{x_n}{x_k} A_n = A_k$$

proving linear dependence.
