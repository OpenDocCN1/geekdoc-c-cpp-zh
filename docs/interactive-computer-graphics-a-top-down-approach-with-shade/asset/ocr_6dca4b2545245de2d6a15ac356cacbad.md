![](bbox=[0.05, 0.1, 0.25, 0.26])

FIGURE 9.30 Complex plane.

# ## 9.8.5 The Mandelbrot Set

The famous Mandelbrot set is an interesting example of fractal geometry that can be generated easily with OpenGL’s pixel drawing functionality. Although the Mandelbrot set is easy to generate, it shows infinite complexity in the patterns it generates. It also provides a good example of generating images and using color lookup tables. In this discussion, we assume that you have a basic familiarity with complex arithmetic.

We denote a point in the complex plane as

```
z = x + iy,
```

where x is the real part and y is the imaginary part of z (Figure 9.30). If z1 = x1 + iy1 and z2 = x2 + iy2 are two complex numbers, complex addition and multiplication are defined by

```
z1 + z2 = x1 + x2 + i(y1 + y2),
```

```
z1 z2 = x1 x2 - y1 y2 + i(x1 y2 + x2 y1).
```

The pure imaginary number i has the property that i^2 = -1. A complex number z has magnitude given by

```
|z|^2 = x^2 + y^2.
```

In the complex plane, a function

```
w = F(z)
```

maps complex points into complex points. We can use such a function to define a complex recurrence of the form

```
z_{k+1} = F(z_k),
```

where z_0 = c is a given initial point. If we plot the locations of z_k for particular starting points, we can see several of the possibilities in Figure 9.31. For a particular