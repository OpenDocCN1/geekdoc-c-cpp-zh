# 31.2.5 Solution

Equation (31.27) can be solved for

```
\frac{dT}{dx}(x_1) = 66 \qquad T_2 = 173.75 \qquad T_3 = 245
T_4 = 253.75 \qquad \frac{dT}{dx}(x_5) = -34
```

# 31.2.6 Postprocessing

The results can be displayed graphically. Figure 31.8 shows the finite-element results along with the exact solution. Notice that the finite-element calculation captures the overall trend of the exact solution and, in fact, provides an exact match at the nodes. However, a discrepancy exists in the interior of each element due to the linear nature of the shape functions.

# 31.3 TWO-DIMENSIONAL PROBLEMS

Although the mathematical “bookkeeping” increases markedly, the extension of the finite-element approach to two dimensions is conceptually similar to the one-dimensional applications discussed to this point. It thus follows the same steps as were outlined in Sec. 31.1.

# 31.3.1 Discretization

A variety of simple elements such as triangles or quadrilaterals are usually employed for the finite-element mesh in two dimensions. In the present discussion, we will limit ourselves to triangular elements of the type depicted in Fig. 31.9.

# 31.3.2 Element Equations

Just as for the one-dimensional case, the next step is to develop an equation to approximate the solution for the element. For a triangular element, the simplest approach is the linear polynomial [compare with Eq. (31.1)]

```
u(x, y) = a_0 + a_1 x + a_2 y
```

# FIGURE 31.9 A triangular element.

![](bbox=[0.52, 0.76, 0.77, 0.94])