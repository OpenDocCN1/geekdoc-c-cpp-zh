
## IN YOUR WORDS

- 27. Describe how you can tell by inspecting the standard equation of an ellipse whether it is a horizontal or a vertical ellipse.
- 28. Explain how to use the endpoints of the axes to locate the foci of an ellipse.

## 15.5 THE HYPERBOLA

The fourth and last conic section that we study is the hyperbola. A hyperbola is the set of points in a plane for which the difference of the distances of the points from two fixed points is a constant. As with the ellipse, each of the fixed points is called a focus. The transverse axis is the line segment through the two foci with its endpoints on the hyperbola. The endpoints of the transverse axis are called the vertices.

![](img/dc317dd5d49b1e251f8b6236a66beb18_786_0.png)

A hyperbola is shown by the blue curve in Figure 15.43. In Figure 15.43, the foci are labeled F and F' and the vertices V and V'. The center C of the hyperbola is the midpoint of the foci. The line segment through the center that is perpendicular to the transverse axis is called the conjugate axis. The endpoints of the conjugate axis, labeled W and W' in Figure 15.43, are not on the hyperbola. We will learn how to determine the length of the conjugate axis later in this section.

If we draw a hyperbola with its center at the origin and its transverse axis along the x-axis, we get a figure like the one in Figure 15.44. If P(x, y) is any point on the hyperbola, the distance from P to F, d1, minus the distance from P to F', d2, is a constant. The difference of the distances is |d1 - d2| = |(c - a) - (-c + a)| = 2a, a > 0.

![](img/dc317dd5d49b1e251f8b6236a66beb18_786_1.png)

Here we will use the distance formulas d1 = \sqrt{(x - c)^2 + y^2} and d2 = \sqrt{(x + c)^2 + y^2}. As a result, we compute the difference of the distances as

$$
\left| \sqrt{(x - c)^2 + y^2} - \sqrt{(x + c)^2 + y^2} \right| = 2a
$$

or

$$
\sqrt{(x - c)^2 + y^2} - \sqrt{(x + c)^2 + y^2} = \pm 2a
$$

Using the same technique we used on the ellipse, we get

$$
c^2x^2 - a^2x^2 - a^2y^2 = a^2c^2 - a^4
$$

or

$$
x^2(c^2 - a^2) - a^2y^2 = a^2(c^2 - a^2)
$$

If we let b^2 = c^2 - a^2, this can be written as b^2x^2 - a^2y^2 = a^2b^2. Dividing both sides by a^2b^2, the equation becomes

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1
$$

which is one of the standard equations for a hyperbola. It can be shown that the lines $y = \frac{b}{a}x$ and $y = -\frac{b}{a}x$ are the hyperbola's asymptotes.

### STANDARD EQUATION: HYPERBOLA WITH A HORIZONTAL MAJOR AXIS

The standard equation of a hyperbola with center at (0, 0) and the major axis on the x-axis is

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1
$$

- The vertices are $(-a, 0)$ and $(a, 0)$.
- The endpoints of the conjugate axis are $(0, -b)$ and $(0, b)$.
- The foci are at $(-c, 0)$ and $(c, 0)$, where $c^2 = a^2 + b^2$.
- The lines $y = \frac{b}{a}x$ and $y = -\frac{b}{a}x$ are asymptotes of this hyperbola.

![](img/dc317dd5d49b1e251f8b6236a66beb18_787_0.png)

Figure 15.45

The asymptotes provide convenient guidelines for drawing hyperbolas. Asymptotes are easily drawn as the diagonals of a rectangle. The midpoints of the sides of the rectangles are the vertices and the endpoints of the conjugate axis, as shown in Figure 15.45.

If the transverse axis is along the y-axis and the conjugate axis is along the x-axis, the hyperbola has a second standard form.

### STANDARD EQUATION: HYPERBOLA WITH A VERTICAL MAJOR AXIS

The standard equation of a hyperbola with center at (0, 0) and the major axis on the y-axis is

$$
\frac{y^2}{a^2} - \frac{x^2}{b^2} = 1
$$

- The vertices are $(0, -a)$ and $(0, a)$.
- The endpoints of the conjugate axis are $(-b, 0)$ and $(b, 0)$.
- The foci are at $(0, -c)$ and $(0, c)$, where $c^2 = a^2 + b^2$.
- The lines $y = \frac{a}{b}x$ and $y = -\frac{a}{b}x$ are asymptotes of this hyperbola.

### CAUTION

The formulas relating $a, b,$ and $c$ for the hyperbola are different from the corresponding formulas for the ellipse.

### For the ellipse

$c^2 = |a^2 - b^2|$ (See Figure 15.46a)  
$a > c$ (See Figure 15.46b)

![](img/dc317dd5d49b1e251f8b6236a66beb18_788_0.png)

Figure 15.46a

![](img/dc317dd5d49b1e251f8b6236a66beb18_788_1.png)

Figure 15.46b

### For the hyperbola

$c^2 = a^2 + b^2$ (See Figure 15.47a)  
$c > a$ (Figure 15.47b)

![](img/dc317dd5d49b1e251f8b6236a66beb18_788_2.png)

Figure 15.47a

![](img/dc317dd5d49b1e251f8b6236a66beb18_788_3.png)

Figure 15.47b

### EXAMPLE 15.38

Discuss and graph the equation $16x^2 - 9y^2 = 144$.

SOLUTION To get the equation in standard form, we divide both sides by 144 and obtain the equation:

$$
\frac{x^2}{9} - \frac{y^2}{16} = 1
$$

This is the equation of a hyperbola with center $(0, 0)$. The transverse axis is the x-axis. Also, $a^2 = 9$ and $b^2 = 16$, so $c^2 = a^2 + b^2 = 9 + 16 = 25$. The foci are at $F(5, 0)$ and $F'(-5, 0)$, the vertices at $V(3, 0)$ and $V'(-3, 0)$, and the endpoints of the conjugate axis at $W(0, 4)$ and $W'(0, -4)$. If we form the rectangle with midpoints of its sides $V, V', W,$ and $W'$ and draw its diagonals, we get the asymptotes $y = \frac{4}{3}x$ and $y = -\frac{4}{3}x$ shown by the dotted lines in Figure 15.48. The sketch of the graph is shown by the solid curve in Figure 15.48.

![](img/dc317dd5d49b1e251f8b6236a66beb18_788_4.png)

Figure 15.48

### EXAMPLE 15.39

Discuss and graph the equation $9y^2 - 16x^2 = 144$.

SOLUTION Again, we divide both sides by 144 to get

$$
\frac{y^2}{16} - \frac{x^2}{9} = 1
$$

This is the equation of a hyperbola with center (0, 0). The transverse axis is the y-axis. Also, $a^2 = 16$ and $b^2 = 9$, so $c^2 = 25$. The foci are at $F(0, 5)$ and $F'(0, -5)$, the vertices at $V(0, 4)$ and $V'(0, -4)$, and the endpoints of the conjugate axis at $W(3, 0)$ and $W'(-3, 0)$. This hyperbola has the same asymptotes as the hyperbola in Example 15.38. The sketch of this hyperbola is shown by the dotted curves in Figure 15.48. The hyperbolas in Examples 15.38 and 15.39 are called conjugate hyperbolas, because they have the same set of asymptotes.

### EXAMPLE 15.40

Find the equation of a hyperbola with center (0, 0), a focus at (6, 0), and a vertex at (-3, 0).

SOLUTION The second focus is at (-6, 0), and the second vertex at (3, 0). Since the foci and vertices are on the x-axis, it is the transverse axis. The equation is

$$
\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1
$$

Since $a = 3$ and $c = 6$, then $b^2 = c^2 - a^2 = 36 - 9 = 27$. The equation of this hyperbola is

$$
\frac{x^2}{9} - \frac{y^2}{27} = 1
$$

or $27x^2 - 9y^2 = 243$.

![](img/dc317dd5d49b1e251f8b6236a66beb18_789_0.png)

### REFLECTIVE PROPERTIES OF HYPERBOLAS

Like the other conic sections, hyperbolas are used in many of today's technological applications. A three-dimensional object called a *hyperboloid of revolution* is formed when a hyperbola is revolved around its transverse axis of symmetry (see Figure 15.49). Notice that a hyperboloid of revolution normally uses only one branch of the hyperbola. Uses of these hyperboloids of revolution are based on the fact that rays aimed at one focus of a hyperbolic reflector are reflected so that they pass through the other focus. Hyperbolas are frequently used to locate the source of a sound or radio signal. In Exercise Set 15.5, Exercise 18 describes how a system called LORAN (for Long RAnge Navigation) uses hyperbolas as aids for navigation. A telescope can use both a hyperbolic lens and a parabolic lens. The main lens is parabolic with its focus at $F_1$ and vertex at $F_2$. A second lens is hyperbolic with its foci at $F_1$ and $F_2$, as shown in Figure 15.50. The eye is positioned at $F_2$. The key to this arrangement is that the same point, $F_1$, is both the focus of the parabola and a focus of the hyperbola.

![](img/dc317dd5d49b1e251f8b6236a66beb18_789_1.png)

## APPLICATION GENERAL TECHNOLOGY

### EXAMPLE 15.41

![](img/dc317dd5d49b1e251f8b6236a66beb18_790_0.png)

As we will see in Section 15.6, many telescopes use both a parabolic reflector and a hyperbolic reflector. In this example, we shall examine a simple hyperbolic reflector. In Section 15.6, we shall consider an application that involves both parabolic and hyperbolic reflectors.

A hyperbolic reflector is designed to fit in a confined area. It is possible to get the foci so they are 8 ft apart and one vertex is 3 ft from a focus. What is the equation for this hyperbolic reflector?

SOLUTION We shall arrange this reflector on a coordinate system, so that the transverse axis is on the x-axis and the center is at the origin. A cross-section through the axis of this hyperbolic reflector has been drawn on the desired coordinate system in Figure 15.51.

Since the foci are 8 ft apart, it means that the foci are at (-4, 0) and (4, 0). The given vertex is 3 ft from one of the foci (and hence, 5 ft from the other), so it is at (-1, 0) or (1, 0). We have a = 1 and c = 4, so b^2 = c^2 - a^2 = 4^2 - 1^2 = 15.

Thus, the desired equation is $\frac{x^2}{1} - \frac{y^2}{15} = 1$.

### USING A GRAPHING CALCULATOR

When using a graphing calculator, choose a viewing window that places the endpoints of the transverse and conjugate axes substantially from the edge of the window. The next example will give a way to estimate where to put the viewing window. Again, since the calculator will graph only a function, you will need to solve the equation algebraically for y and then graph the two functions that result.

### EXAMPLE 15.42

Use a graphing calculator to graph $\frac{x^2}{25} - \frac{y^2}{81} = 1$.

SOLUTION Since this is in standard form, we see that this is a horizontally oriented hyperbola. Here $a^2 = 25$, so $a = 5$ and $b^2 = 81$, so $b = 9$. A viewing window that sets $Xmin = -5$, $Xmax = 5$, $Ymin = -9$, and $Ymax = 9$ would only show the vertices of the hyperbola. Thus, we need a wider window. As a rough rule, we will use $2a$ and $2b$ to set the window settings. For this hyperbola, we will use a viewing window that sets $Xmin = -10$, $Xmax = 10$, $Ymin = -18$, and $Ymax = 18$.

Next, solve the equation for $y$:

$$
\frac{x^2}{25} - \frac{y^2}{81} = 1
$$

$$
\frac{y^2}{81} = \frac{x^2}{25} - 1
$$

$$
y^2 = 81\left(\frac{x^2}{25} - 1\right)
$$
