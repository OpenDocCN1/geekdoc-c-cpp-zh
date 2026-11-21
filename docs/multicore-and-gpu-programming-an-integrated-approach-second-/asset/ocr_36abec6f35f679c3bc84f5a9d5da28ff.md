![](bbox=[0.226, 0.126, 0.715, 0.296])

FIGURE 2.1 An illustration of how a 3 x 3 kernel is applied to the pixel values of an image to produce a desired effect. The shown 3 x 3 matrix produces a blurring effect. The new pixel values for the image on the right are produced by accumulating the products of the kernel weights and the pixel values of the area surrounding the pixel's location.

its general form it cannot be optimally solved for non-trivial graphs. A number of heuristics can be employed instead.

Additionally, performance can be improved by duplicating computations, thus eliminating the need to communicate their results [10].

As an example of how PCAM can be applied, let us consider the problem of parallelizing a low-level image processing algorithm such as image convolution, which can be used for noise filtering, edge detection, or other applications, based on the kernel used. The kernel is a square matrix with weights that are used in the calculation of the new pixel data. An illustration for a blur effect kernel is shown in Fig. 2.1.

Convolution between a kernel K of – odd – size n and an image f is defined by the formula

```
g(x, y) = \sum_{i=-n2}^{n2} \sum_{j=-n2}^{n2} k(n2 + i, n2 + j) f(x - i, y - j). \quad (2.1)
```

where n = \lfloor \frac{n}{2} \rfloor. If for example a 3 x 3 kernel is used,

```
K = \begin{vmatrix} k_{0,0} & k_{0,1} & k_{0,2} \\ k_{1,0} & k_{1,1} & k_{1,2} \\ k_{2,0} & k_{2,1} & k_{2,2} \end{vmatrix} . \quad (2.2)
```

then for each pixel at row i and column j, the new pixel value v'_{i,j} resulting from the convolution is determined by the values of the pixel and its eight neighbors according to the formula

```
v'_{i,j} = v_{i-1,j-1} \cdot k_{2,2} + v_{i-1,j} \cdot k_{2,1} + v_{i-1,j+1} \cdot k_{2,0} + \\ v_{i,j-1} \cdot k_{1,2} + v_{i,j} \cdot k_{1,1} + v_{i,j+1} \cdot k_{1,0} + \\ v_{i+1,j-1} \cdot k_{0,2} + v_{i+1,j} \cdot k_{0,1} + v_{i+1,j+1} \cdot k_{0,0}. \quad (2.3)
```