
## EXERCISES

- 1. Use stick to draw the first letter of your initials. It is necessary to go over some lines twice to produce some letters (such as B). After exiting stick, save your work in an appropriately named matrix. For example, my initials are RCP. I use stick to draw an R. After exiting stick, I save my work in a matrix called R by entering R=FIG at the MATLAB prompt.

- 2. To see the fruits of your labor from Exercise 1, you can use the MATLAB plot command. For example, to see my (presumably beautiful) R, I write

```
cla;
plot( R(1,:), R(2,:) )
```

This tells MATLAB to first clear the figure and then plot the first row of R as x values and the second as y values. Plot your first initial. [Note: If you have exited the Figure window, you will need to first enter the line hold on; axis equal in order to get the right proportions for your initial.]

- 3. The transformation defined by the matrix in Example 1 above is a shear along the y axis. To see what a shear would do to my R, I enter the matrix M from Example 1 into MATLAB and set SR=M*R. This has the effect of multiplying each column of R by M and storing in a matrix SR. I then plot SR just as in Exercise 2. Plot the image of your first initial under the shear. [Note: You will need to enlarge the viewing window to see your output. The command axis([0,2,0,2]) should make it large enough.]

- 4. Use a rotation matrix to plot the image of your first initial under rotation by 20 degrees counterclockwise. [Notes: MATLAB works in radians, so you will need to convert from degrees to radians. You might want to read the MATLAB help entry for cos. See the note in Exercise 3 about enlarging the viewing window.]

- 5. Use stick to create appropriately named matrices to represent your other initials. For example, I would draw a C and save it in a matrix called C, and draw a P and save it in matrix P. Then get MATLAB to plot each of the letters you created on the same graph: quite a mess.
  - Try to find a way of shifting the letters over so that your initials appear in order. [Note: If M is a matrix in MATLAB, then the command M=M+1 will add 1 onto every entry of M. (You will need to change the size of the viewing window. See the note in Exercise 3.)]

- 6. Let S be the transformation of R^2 into itself defined by stipulating that S(X) is the result of shifting X one unit to the right. Show graphically that S is not linear. Specifically, use the first letter of your initial to show that S(2X) != 2S(X).

- 7. For items (a)-(d), find a matrix M for which multiplication by M:
  - (a) Flips your initials upside down
  - (b) Flips your initials left to right
  - (c) Rotates your initials by 20 degrees
  - (d) Shears your initials along the x-axis
  For each of your matrices, plot the effect of the matrix on your first initial.

- 8. Plot the effects of the following transformations on your first initial:
  - (a) A shear along the x axis followed by a rotation of 20 degrees
  - (b) A rotation of 20 degrees followed by a shear along the x axis
  - (c) A shear along the x axis followed by a shear along the y axis
  - (d) A shear along the y axis followed by a shear along the x axis

## 3.2 MATRIX MULTIPLICATION (COMPOSITION)

In applications, one sometimes needs to construct transformations that transform one specific set onto another.

### EXAMPLE 3.4

Find a matrix C such that multiplication by C transforms the circle x^2 + y^2 = 1 onto the ellipse indicated in Figure 3.6.

Solution. In Exercise 3.3 on page 157 we found that multiplication by the following matrix A "stretches" the circle x^2 + y^2 = 1 onto the ellipse in Figure 3.7.

```
A = [2 0]
    [0 3]
```

![](img/424a3dbd3bb34a79d970369378aa2955_185_0.png)

FIGURE 3.6 A rotated ellipse.

![](img/424a3dbd3bb34a79d970369378aa2955_186_0.png)

FIGURE 3.7 A composite transformation.

From formula (3.1) on page 150, multiplication by

```
R_{\pi/4} = \begin{bmatrix} \cos(\pi/4) & -\sin(\pi/4) \\ \sin(\pi/4) & \cos(\pi/4) \end{bmatrix} = \begin{bmatrix} \sqrt{2}/2 & -\sqrt{2}/2 \\ \sqrt{2}/2 & \sqrt{2}/2 \end{bmatrix}
```

rotates this ellipse onto the desired ellipse. Thus, the transformation that transforms X into

```
Y = R_{\pi/4}(AX)
```

will transform the circle onto the rotated ellipse (Figure 3.7). To express this as a matrix transformation, let the columns of A be A_1 and A_2 and let X = [x_1  x_2]^T. Then,

```
Y = R_{\pi/4}(AX) = R_{\pi/4}(x_1 A_1 + x_2 A_2) = x_1 R_{\pi/4} A_1 + x_2 R_{\pi/4} A_2
```

This formula describes multiplication by the matrix C whose columns are R_{\pi/4}A_1 and R_{\pi/4}A_2. Explicitly, then, we have

```
C = \left[ \begin{bmatrix} \sqrt{2}/2 & -\sqrt{2}/2 \\ \sqrt{2}/2 & \sqrt{2}/2 \end{bmatrix} \begin{bmatrix} 2 \\ 0 \end{bmatrix}, \begin{bmatrix} \sqrt{2}/2 & -\sqrt{2}/2 \\ \sqrt{2}/2 & \sqrt{2}/2 \end{bmatrix} \begin{bmatrix} 0 \\ 3 \end{bmatrix} \right] = \begin{bmatrix} \sqrt{2} & -3\sqrt{2}/2 \\ \sqrt{2} & 3\sqrt{2}/2 \end{bmatrix}
```

In words, we would say that C is "R_{\pi/4} times the columns of A."

In Example 1, the desired transformation was constructed by successively applying two transformations: first we stretched the circle; then we rotated the result. The process of successively applying transformations is called composition, and the resulting transformation is called the composite transformation.

### Definition 3.5

Let \(\mathcal{U}\), \(\mathcal{V}\), and \(\mathcal{W}\) be sets and let \(T : \mathcal{U} \to \mathcal{V}\) and \(S : \mathcal{V} \to \mathcal{W}\) be transformations. Then the **composite** of \(S\) with \(T\) is the transformation \(S \circ T\) of \(\mathcal{U}\) into \(\mathcal{W}\) defined by

\(S \circ T(X) = S(T(X))\)

It is crucially important that the composite of two matrix transformations (if defined) is itself a matrix transformation. The proof is virtually identical to the computations done in Example 1. Specifically, let \(A\) and \(B\) be matrices of size \(m \times n\) and \(n \times p\), respectively. Then \(T_B : \mathbb{R}^p \to \mathbb{R}^n\) and \(T_A : \mathbb{R}^n \to \mathbb{R}^m\) so \(T_A \circ T_B\) is defined and transforms \(\mathbb{R}^p\) into \(\mathbb{R}^m\) as in Figure 3.8.

If we successively multiply \(X = [x_1, x_2, \dots, x_n]^T\) by \(B\) and then \(A\), we obtain

\(A(BX) = A(x_1 B_1 + x_2 B_2 + \cdots + x_n B_n) = x_1 A B_1 + x_2 A B_2 + \cdots + x_n A B_n\)

where the \(B_i\) are the columns of \(B\). The expression on the right is the product of \(X\) with the matrix whose \(i\)th column is \(AB_i\). These comments inspire the following definition and prove the following proposition.

### Definition 3.6

Let \(A\) and \(B\) be \(m \times n\) and \(n \times p\) matrices, respectively. Write \(B = [B_1, B_2, \dots, B_p]\), where the \(B_i\) are the columns of \(B\). Then the **matrix product** of \(A\) and \(B\) is the \(m \times p\) matrix

\(AB = [AB_1, AB_2, \cdots, AB_p] \tag{3.3}\)

In words, \(AB\) is "A times the columns of \(B\)."

### Proposition 3.2

Let \(A\) and \(B\) be, respectively, \(m \times n\) and \(n \times p\) matrices. Then for all \(X \in \mathbb{R}^q\)

\(A(BX) = (AB)X\)

It is important to note that the product of an \(m \times n\) and a \(q \times p\) matrix is only defined if \(n = q\). The product of an \(m \times n\) with an \(n \times p\) matrix has size \(m \times p\):

| A | B | = | AB |
|---|---|---|---|
| \(m \times n\) | \(n \times p\) | | \(m \times p\) |

It follows from formula (1.43) on page 78 that

```
(AB)_{ij} = (AB)_{ij}
= a_{i1}b_{1j} + a_{i2}b_{2j} + \dots + a_{in}b_{nj}
= A_i . B_j
```

where A_i is the ith row of A and B_j is the jth column of B.

### EXAMPLE 3.5

Compute AB, where A and B are as follows:

- (a) 
  A = \begin{bmatrix} 1 & 2 \\ 2 & 3 \end{bmatrix}, B = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{bmatrix}

- (b) 
  A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & -3 & 3 \\ 6 & -5 & 4 \end{bmatrix}, B = \begin{bmatrix} 1 & 0 \\ 3 & -1 \\ 7 & 1 \end{bmatrix}

Solution. From formula (3.3), the product in part (a) is

```
AB = \begin{bmatrix} A [1], A [2], A [3] \end{bmatrix} = \begin{bmatrix} 9 & 12 & 15 \\ 14 & 19 & 24 \end{bmatrix}
```

Similarly, for part (b),

```
AB = \begin{bmatrix} A [1], A [3], A [7] \end{bmatrix} = \begin{bmatrix} 14 & -1 \\ 14 & 6 \\ 19 & 9 \end{bmatrix}
```

Proposition 3.2 has an interesting consequence. Recall that the identity transformation i_V on a set V transforms each X into itself. It follows that if T : V -> W is any transformation, then

```
T \circ i_V = T = i_W \circ T
```

The n x n identity matrix I is the matrix for the identity transformation on R^n. It follows from Proposition 3.2 that for any m x n matrix A

```
AI = A = IA
```

where the first I is the m x m identity matrix and the second is the n x n identity matrix. This equation says that the identity matrix behaves like the number 1 in
