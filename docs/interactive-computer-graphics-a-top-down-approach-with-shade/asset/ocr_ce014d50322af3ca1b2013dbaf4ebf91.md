```
y = ax + b,
z = cx + d
```

describe a line in three dimensions, but these equations cannot represent a line in a plane of constant x. Likewise, a surface represented by an equation of the form z = f(x, y) cannot represent a sphere, because a given x and y can generate zero, one, or two points on the sphere.

# 10.1.2 Implicit Representations

Most of the curves and surfaces with which we work have implicit representations. In two dimensions, an implicit curve can be represented by the equation

```
f(x, y) = 0,
```

Our two examples—the line and the circle centered at the origin—have the respective representations

```
ax + by + c = 0,
x^2 + y^2 - r^2 = 0.
```

The function f, however, is really a testing, or membership, function that divides space into those points that belong to the curve and those that do not. It allows us to take an x, y pair and to evaluate f to determine whether this point lies on the curve. In general, however, it gives us no analytic way to find a value y on the curve that corresponds to a given x, or vice versa. The implicit form is less coordinate-system-dependent than is the explicit form, however, in that it does represent all lines and circles.

In three dimensions, the implicit form

```
f(x, y, z) = 0
```

describes a surface. For example, any plane can be written as

```
ax + by + cz + d = 0
```

for constants a, b, c, and d, and a sphere of radius r centered at the origin can be described by

```
x^2 + y^2 + z^2 - r^2 = 0.
```

Curves in three dimensions are not as easily represented in implicit form. We can represent a curve as the intersection, if it exists, of the two surfaces:

```
f(x, y, z) = 0,
g(x, y, z) = 0.
```