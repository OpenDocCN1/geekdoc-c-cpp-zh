![](bbox=[0.05, 0.12, 0.3, 0.31])

We can simplify this test even further if we note that usually it is applied after transformation to normalized device coordinates. In this system, all views are orthographic, with the direction of projection along the z-axis. Hence, in homogeneous coordinates,

```
v = [ 0 ]
    [ 0 ]
    [ 1 ]
    [ 0 ]
```

Thus, if the polygon is on the surface

```
ax + by + cz + d = 0
```

in normalized device coordinates, we need only to check the sign of c to determine whether we have a front- or back-facing polygon. This test can be implemented easily in either hardware or software, we must simply be careful to ensure that removing back-facing polygons is correct for our application.

There is another interesting approach to determining back faces. The algorithm is based on computing the area of the polygon in screen coordinates. Consider the polygon in Figure 6.48 with n vertices. Its area a is given by

```
a = 1/2 \sum_i (y_{i+1} + y_i)(x_{i+1} - x_i)
```

where the indices are taken modulo n (see Exercise 6.28). A negative area indicates a back-facing polygon.

# 6.11.5 The z-Buffer Algorithm

The z-buffer algorithm is the most widely used hidden-surface-removal algorithm. It has the advantages of being easy to implement, in either hardware or software, and of being compatible with pipeline architectures, where it can execute at the speed at