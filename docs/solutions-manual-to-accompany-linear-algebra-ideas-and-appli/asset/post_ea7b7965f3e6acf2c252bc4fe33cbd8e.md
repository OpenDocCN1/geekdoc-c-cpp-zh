
of the form [x, 0, 0]' transform under multiplication by \( R^c_\psi \). Reason similarly for (b) and (c).

```
(a) \( R^c_\psi = \begin{bmatrix} 1 & 0 & 0 \\ 0 & \cos \psi & -\sin \psi \\ 0 & \sin \psi & \cos \psi \end{bmatrix} \qquad \qquad (b) \quad R^c_\psi = \begin{bmatrix} \cos \psi & 0 & -\sin \psi \\ 0 & 1 & 0 \\ \sin \psi & 0 & \cos \psi \end{bmatrix} \)

(c) \(\checkmark R^c_\psi = \begin{bmatrix} \cos \psi & -\sin \psi & 0 \\ \sin \psi & \cos \psi & 0 \\ 0 & 0 & 1 \end{bmatrix}\)
```

## 3.10 \(\checkmark\) Consider the points

```
\( X_1 = [1, 1]', X_2 = [2, 2]' \\
Y_1 = [4, 5]', Y_2 = [5, 6]' \)
```

Is it possible to find a 2 x 2 matrix A for which multiplication by A transforms \( X_1 \) into \( Y_1 \) and \( X_2 \) into \( Y_2 \)? [Hint: How are \( X_1 \) and \( X_2 \) related?]

## 3.11 Consider the points

```
\( X_1 = [1, 1]', X_2 = [2, 3]', X_3 = [3, 4]' \\
Y_1 = [1, 0]', Y_2 = [0, 1]', Y_3 = [2, 2]' \)
```

Is it possible to find a 2 x 2 matrix A for which multiplication by A transforms \( X_1 \to Y_1, X_2 \to Y_2 \), and \( X_3 \to Y_3 \)?

## 3.12 Let A be a 2 x 3 matrix for which multiplication by A transforms [2, 1, 1]' onto [1, 1]' and [1, 1, 1]' onto [-1, -2]'.

- (a) \(\checkmark\) Determine, if possible, what multiplication by A transforms [0, 1, 1]' to. [Hint: How does [0, 1, 1]' relate to [1, 1, 1]' and [2, 1, 1]?]

- (b) Suppose that it is also true that multiplication by A transforms [0, 0, 1]' onto [3, -5]'. Determine what A transforms [2, 3, 1]' to.

- (c) \(\checkmark\) Find A. [Hint: The columns of A are \( A_1, A_2 \), and \( A_3 \).]

## 3.13 Although it seems silly, it is possible to do elementary row operations on \( n \times 1 \) matrices. Every such operation defines a transformation of \( \mathbb{R}^n \) into \( \mathbb{R}^n \). For example, if we define a transformation of \( \mathbb{R}^3 \) into \( \mathbb{R}^3 \) by "add twice row 1 to row 3," this transformation transforms

```
\(\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix} \to \begin{bmatrix} x_1 \\ x_2 \\ x_3 + 2x_1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 2 & 0 & 1 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}\)
```

Since this transformation is described by a matrix, we see that our elementary row operation defines a linear transformation. A transformation defined by a single elementary row operation is called an **elementary transformation** and the matrix that describes such a transformation is called an **elementary matrix**.

Find matrices that describe the following elementary row operations on \(\mathbb{R}^n\) for the given value of \(n\).

- (a) Add twice row 2 to row 2 in \(\mathbb{R}^4\).

- (b) Multiply row 2 by 17 in \(\mathbb{R}^3\).

- (c) Interchange rows 1 and 2 in \(\mathbb{R}^4\).

## 3.14

Let \(T : \mathbb{R}^2 \to \mathbb{R}^2\) be defined by

```
\(T([x, y]^t) = [x, y(1 + x^2)]^t\)
```

- (a) Show that \(T\) is not a linear transformation by finding two specific points (reader's choice) \(X\) and \(Y\) such that \(T(X+Y) \neq T(X) + T(Y)\).

- (b) On a graph, draw the lines \(x = n\) and \(y = m\) for \(n\) and \(m\) having the values 0, 1, 2. (There will be six lines.) On a separate graph, draw the image of these lines under \(T\). The purpose here is to understand how \(T\) transforms squares. You will notice that the squares become increasingly "warped" as you move away from the origin.

## 3.15

Prove that each of the transformations in (a)-(f) is linear, and find a matrix \(A\) such that \(T(X) = AX\).

- (a) \(T : \mathbb{R}^3 \to \mathbb{R}^2, T([x, y, z]^t) = [2x + 3y - 7z, 0]^t\)

- (b) \(T : \mathbb{R}^2 \to \mathbb{R}^3, T([x, y]^t) = [x + y, -y, x + 2y]^t\)

- (c) \(T : \mathbb{R}^2 \to \mathbb{R}^3, T([x, y]^t) = [2x + 3y, 2y + x, -3x - y]^t\)

- (d) \(T : \mathbb{R}^4 \to \mathbb{R}^3, T([x_1, x_2, x_3, x_4]^t) = [x_1, x_2, x_3]^t\)

- (e) \(T : \mathbb{R}^3 \to \mathbb{R}^2, T([x, y, z]^t) = [2x + 3y - 7z, y - z]^t\)

- (f) \(T : \mathbb{R}^3 \to \mathbb{R}^3, T([x, y, z]^t) = [z, x, y]^t\)

## 3.16

What is the image of all \(\mathbb{R}^3\) under the transformation \(T\) in Exercise 3.15.a? The equation \(2x + 3y - 7z = 0\) describes a plane in \(\mathbb{R}^3\). What is the image of this plane under \(T\)? What is the image of this plane under \(T\)? How, geometrically, would you describe the set of \([x, y, z]^t\) such that \(T([x, y, z]^t) = [-3, 0]^t\)?

## 3.17

What matrix describes rotation in \(\mathbb{R}^2\) clockwise by \(\theta\) radians?

## 3.18

In the text, it was shown that a linear transformation from \(\mathbb{R}^n\) to \(\mathbb{R}^m\) transforms line segments onto line segments. Prove that such a transformation will in fact transform midpoints onto midpoints. [The midpoint of the segment from \(X\) to \(Y\) is \((X + Y)/2\).]

## 3.19

Let \(C([-1, 1])\) be the vector space of continuous functions on the interval \([-1, 1]\) and define \(T : C([-1, 1]) \to \mathbb{R}\) by

```
\(T(f) = \int_{-1}^{1} f(x) \, dx\)
```

Thus, for example,

```
T(x^3) = \int_{-1}^1 x^3 dx = \frac{x^4}{4} \Big|_{-1}^1 = 0
```

- (a) Let $f(x) = e^x$ and $g(x) = x^2$ for $-1 \le x \le 1$. Show by direct computation that

```
T(2f + 3g) = 2T(f) + 3T(g)
```

- (b) Prove that $T$ is a linear transformation.

- (c) Let $S$ be the transformation defined by

```
S(f) = \int_{-1}^1 (f(x))^2 dx
```

Show by explicit computation that $S(2e^x) \ne 2S(e^x)$. Is $S$ linear?

- (d) For the transformation $S$ in part (c), find two functions $f$ and $g$, $f \ne g$, such that $S(f + g) \ne S(f) + S(g)$.

- (e) Let $U$ be defined by

```
U(f) = \int_{-1}^1 f(x) x dx
```

Is $U$ linear? Prove your answer.

## 3.20 Let $D : C^\infty(\mathbb{R}) \to C^\infty(\mathbb{R})$ be defined by

```
D(f) = \frac{df}{dx}
```

- (a) Let $f(x) = e^x$ and $g(x) = x^2$. Show by direct computation that

```
D(2f + 3g) = 2D(f) + 3D(g)
```

- (b) Prove that $D$ is a linear transformation.

- (c) Let $U : C^\infty(\mathbb{R}) \to C^\infty(\mathbb{R})$ be defined by

```
U(f) = D(xf)
```

Is $U$ linear? If so, prove it. If not, show by an explicit example that one of the linearity properties fails.

## 3.21 Let \(\mathcal{V}\) and \(\mathcal{W}\) be vector spaces. Let \(T : \mathcal{V} \to \mathcal{W}\) be a linear transformation. Prove that \(T(0) = 0\). (Note: You should not assume that \(T\) is a matrix transformation. Instead, think about the property that in any vector space, \(0.X = 0\).)

## 3.22 \(\checkmark\) Let \(\mathcal{V}\) and \(\mathcal{W}\) be vector spaces. Let \(T : \mathcal{V} \to \mathcal{W}\) be a linear transformation. Let \(\{X_1, X_2, X_3\}\) be a set of three linearly dependent elements in \(\mathcal{V}\). Prove that the set \(\{T(X_1), T(X_2), T(X_3)\}\) is also linearly dependent.

## 3.23 \(\checkmark\) Let \(T : \mathcal{V} \to \mathcal{W}\) be a linear transformation between two vector spaces. We define the nullspace of \(T\) to be the set of \(X\) such that \(T(X) = 0\). Show that the nullspace of \(T\) is a subspace of \(\mathcal{V}\).

## 3.24 Let \(T : \mathcal{V} \to \mathcal{W}\) be a linear transformation between two vector spaces. We define the image \(T(\mathcal{V})\) by \(T(\mathcal{V}) = \{T(X) \mid X \in \mathcal{V}\}\). Thus, the image is the set of \(Y \in \mathcal{W}\) such that the equation \(T(X) = Y\) is solvable for \(X \in \mathcal{V}\). Show that the image of \(T\) is a subspace of \(\mathcal{W}\).

## 3.25 Let \(T : \mathcal{V} \to \mathcal{W}\) be a linear transformation between two vector spaces. Let \(Y_o = T(X_o)\) for some \(X_o \in \mathcal{V}\). Prove that \(T(X) = Y_o\) if and only if \(X = X_o + Z\), where \(Z \in \text{null } T\). [Hint: See the proof of the translation theorem (Theorem 1.10 on page 80).]

## 3.1.1 Computer Projects

Here we present a very simple-minded program for drawing stick figures in MATLAB. To enter into this MATLAB, select the File box and pull down the menu, selecting New M-File. A new window will open. Type the commands below into this window. When finished, select File and then Save. Save it as stick.m. Then select Close from the File menu. (Note: You might want to save your file to a disk as this program will be used again in Section 3.2.)

To run stick, simply type stick in the MATLAB command window. You should see a blank graph with axes \(0 \le x \le 1\) and \(0 \le y \le 1\). You place points on the graph by pointing to where you want each one and clicking with the (left) mouse button. Each subsequent point will be connected to the previous one by a line. At the last point of your figure, use the right mouse button instead of the left. This will cause the program to end. (On a Mac, hold down the shift button while clicking the mouse.)

The program saves each of your points, in the order that you placed them, as the columns of a large matrix called FIG.

```
cla; hold on; axis([0 1 0 1]); grid on;
FIG=[0;0]; i=1; z=1;
while z==1,
  [x,y,z]=ginput(1);
  FIG(:,i)=[x;y]';
  plot(FIG(1,:),FIG(2,:));
  i=i+1;
end
```
