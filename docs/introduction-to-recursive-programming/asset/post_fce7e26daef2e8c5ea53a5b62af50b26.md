
![](img/b600ed831cda07dfedb629b85747f559_107_0.png)

Figure 3.2 Right triangle used for showing trigonometric definitions.

- \(\sin(\alpha) = a/c\)
- \(\tan(\alpha) = \sin(\alpha)/\cos(\alpha) = a/b\)
- \(\sin(0) = 0\)
- \(\sin(30^\circ) = \sin(\pi/6) = 1/2\)
- \(\sin(45^\circ) = \sin(\pi/4) = \sqrt{2}/2\)
- \(\sin(60^\circ) = \sin(\pi/3) = \sqrt{3}/2\)
- \(\sin(90^\circ) = \sin(\pi/2) = 1\)
- \(\sin(\alpha) = -\sin(-\alpha)\)
- \(\cos(\alpha) = b/c\)
- \(\cot(\alpha) = \cos(\alpha)/\sin(\alpha) = b/a\)
- \(\cos(0) = 1\)
- \(\cos(30^\circ) = \cos(\pi/6) = \sqrt{3}/2\)
- \(\cos(45^\circ) = \cos(\pi/4) = \sqrt{2}/2\)
- \(\cos(60^\circ) = \cos(\pi/3) = 1/2\)
- \(\cos(90^\circ) = \cos(\pi/2) = 0\)
- \(\cos(\alpha) = \cos(-\alpha)\)

where sin, cos, tan, and cot denote sine, cosine, tangent, and cotangent, respectively. In most programming languages, the arguments of the trigonometric functions are in radians (one radian is equal to 180/\(\pi\) degrees).

### 3.1.7 Vectors and matrices

A matrix is a collection of numbers (when programming they can be other data types such as characters, Boolean values, etc.) that are arranged in rows and columns forming a rectangular structure. Formally, an \(n \times m\)-dimensional matrix \(\mathbf{A}\) contains \(n\) rows and \(m\) columns of numbers, for \(n \ge 1\) and \(m \ge 1\). Typically, matrices are written within brackets or parentheses:

| a_{1,1} | a_{1,2} | \cdots | a_{1,m} |
| :--- | :--- | :--- | :--- |
| a_{2,1} | a_{2,2} | \cdots | a_{2,m} |
| \vdots | \vdots | \ddots | \vdots |
| a_{n,1} | a_{n,2} | \cdots | a_{n,m} |

where \(a_{i,j}\) denotes the particular element or entry of matrix **A** in its \(i\)-th row and \(j\)-th column.

If one of the dimensions is equal to one the mathematical entity is called a **vector**, while if both dimensions are equal to one the object is called a **scalar** (i.e., a number). In this book we will use a standard notation where matrices are represented by capital boldface letters (**A**), vectors through boldface lower case letters (**a**), and scalars by italic lower case letters or symbols (\(a\)).

The transpose of an \(n \times m\)-dimensional matrix **A** is the \(m \times n\)-dimensional matrix \(\mathbf{A}^T\) whose rows are the columns of **A** (and therefore its columns are the rows of **A**). For example, if:

\(\mathbf{A} = \begin{bmatrix} 3 & 4 & 2 \\ 1 & 8 & 5 \end{bmatrix}, \text{ then } \mathbf{A}^T = \begin{bmatrix} 3 & 1 \\ 4 & 8 \\ 2 & 5 \end{bmatrix}.\)

It is possible to add and multiply matrices (and vectors). The sum \(\mathbf{A} + \mathbf{B}\) is a matrix whose entries are \(a_{i,j} + b_{i,j}\). In other words, matrices (and vectors) are added entrywise. Thus, \(\mathbf{A}\) and \(\mathbf{B}\) must share the same dimensions. For example:

\(\begin{bmatrix} 4 \\ -1 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 3 \\ -7 \end{bmatrix} = \begin{bmatrix} 6 \\ 2 \\ -5 \end{bmatrix},\)

is a basic vector sum.

Instead, multiplication is more complex. Let \(\mathbf{a}\) and \(\mathbf{b}\) be two \(n\)-dimensional (column) vectors. Their dot product, expressed as \(\mathbf{a}^T\mathbf{b}\) (other notations include \(\vec{\mathbf{a}} \cdot \vec{\mathbf{b}}\), or \((\mathbf{a}, \mathbf{b})\)), is defined as the sum of their entrywise products:

\(\mathbf{a}^T\mathbf{b} = \sum_{i=1}^n a_i b_i.\) (3.14)

Vectors of \(n\) components (i.e., defined in \(\mathbb{R}^n\)) also have a geometrical interpretation. It can be shown that:

\(\vec{\mathbf{a}}^T\vec{\mathbf{b}} = |\mathbf{a}| \cdot |\mathbf{b}| \cdot \cos(\alpha),\) (3.15)

where \(\alpha\) is the angle between the vectors \(\mathbf{a}\) and \(\mathbf{b}\), and \(|\cdot|\) denotes the Euclidean norm:

\(|a| = \sqrt{a_1^2 + \cdots + a_n^2}.\) (3.16)

![](img/b600ed831cda07dfedb629b85747f559_109_0.png)

Figure 3.3 Geometric interpretation of vector addition and subtraction.

Alternatively, let A and B be \(n \times m\) and \(m \times p\)-dimensional matrices, respectively. The product C = A·B is an \(n \times p\)-dimensional matrix whose entries are defined as:

```
$c_{i,j} = a_{i,1} \cdot b_{1,j} + a_{i,2} \cdot b_{2,j} + \cdots + a_{i,m} \cdot b_{m,j} = \sum_{k=1}^{m} a_{i,k} \cdot b_{k,j}.$
```

In this case, the number of columns of A (i.e., m) must be the same as the number of rows of B. The entry $c_{i,j}$ corresponds to the dot product between the i-th row of A, and the j-th column of B (which are obviously both vectors). For example:

```
$$\mathbf{A}^T \mathbf{A} = \begin{bmatrix} 3 & 1 \\ 4 & 8 \\ 2 & 5 \end{bmatrix} \cdot \begin{bmatrix} 3 & 4 & 2 \\ 1 & 8 & 5 \end{bmatrix} = \begin{bmatrix} 10 & 20 & 11 \\ 20 & 80 & 48 \\ 11 & 48 & 29 \end{bmatrix},$$
```

which is a symmetric matrix, since it is identical to its transpose.

Vectors can also be regarded as points. Geometrically, adding two vectors u and v can be understood as creating a new vector whose end-point is the result of “concatenating” u and v, as shown in Figure 3.3(a). It therefore follows that the vector that begins at the endpoint of u and ends at the endpoint of v is the vector v - u, as illustrated in (b).

Lastly, a 2-dimensional vector can be rotated counterclockwise $\alpha$ degrees (or radians) by multiplying it times the following “rotation” matrix:

```
$$\mathbf{R} = \begin{bmatrix} \cos(\alpha) & -\sin(\alpha) \\ \sin(\alpha) & \cos(\alpha) \end{bmatrix}, \quad (3.17)$$
```

as shown in Figure 3.4, where u is a column vector (in most mathematical texts vectors are expressed as column vectors).

![](img/b600ed831cda07dfedb629b85747f559_110_0.png)

### Listing 3.1 Measuring execution times through Python's time module.

```
import time
t = time.time()
# execute some code here
elapsed_time = time.time() - t
print(elapsed_time)
```

## 3.2 COMPUTATIONAL TIME COMPLEXITY

The computational time complexity of an algorithm is a theoretical measure of how much time, or how many operations, it needs to solve a problem (Listing 3.1 shows a simple way to measure execution times in practice, through Python's time module). It is determined by analyzing a function, say T, of the input size that quantifies the number of operations for a particular instance. In computer science the efficiency of algorithms is generally studied by contemplating how T behaves when the size of the problem is very large. Moreover, the key factor is the rate at which T grows as the input size tends to infinity. The following subsections explain these ideas and the mathematical notation typically used to characterize computational time complexity. Lastly, while the size of a problem may depend on several factors, in this introductory book we will analyze the computational time complexity of algorithms that solve problems whose size is determined by only one factor. Thus, the runtime cost of the covered algorithms will be determined by a function T(n) of one parameter, where n usually represents the size of the problem.

![](img/b600ed831cda07dfedb629b85747f559_111_0.png)

Figure 3.5 The highest-order term determines the order of growth of a function. For \( T(n) = 0.5n^2 + 20000n + 50000 \) the order is quadratic, since the term \( 0.5n^2 \) clearly dominates the lower-order terms (even added up) for large values of \( n \).

### 3.2.1 Order of growth of functions

The function \( T(n) \) that quantifies the runtime of an algorithm may contain several additive terms that contribute differently to its value for a given input. For example, let \( T(n) = 0.5n^2 + 20000n + 50000 \). For moderate values of \( n \) all of the terms are relevant regarding the magnitude of \( T(n) \). However, as \( n \) increases the leading term (\( 0.5n^2 \)) affects the growth of the function significantly more than the other two (even combined). Therefore, the **order of growth** of the function is characterized by its highest-order term. Figure 3.5 shows a plot of \( 0.5n^2 \) together with \( 20000n + 50000 \). For large inputs it is apparent that the quadratic term dominates the other two, and therefore characterizes the rate of growth of \( T(n) \). The coefficients of the polynomial have been chosen in order to illustrate that they do not play a significant role in determining the function's rate of growth.

Figure 3.6 plots several orders of growth that appear frequently in computational complexity. They can be sorted as follows when considering large values of \( n \):

\( 1 < \log n < n < n \log n < n^2 < n^3 < 2^n < n! \),
