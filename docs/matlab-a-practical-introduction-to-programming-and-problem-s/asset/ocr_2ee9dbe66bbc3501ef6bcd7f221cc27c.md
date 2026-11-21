![](bbox=[0.09, 0.12, 0.5, 0.39])

FIGURE 2.2 Plot of data points from vectors

Also, note that in this case the x values are the indices of the y vector (the y vector has six values in it, so the indices iterate from 1 to 6). When this is the case, it is not necessary to create the x vector. For example, >> plot(y) will plot exactly the same figure without using an x vector.

# Customizing a plot: color, line types, marker types

Plots can be done in the Command Window, as shown here, if they are really simple. However, many times it is desired to customize the plot with labels, titles, and so on, so it makes more sense to do this in a script. Using the help function for plot will show the many options such as the line types and colors.

In the previous script plotonepoint, the string 'r*' specified a red star for the point type. The possible colors are:

+   b blue
+   c cyan
+   g green
+   k black
+   m magenta
+   r red
+   y yellow

The plot symbols, or markers, that can be used are:

+   o circle
+   d diamond
+   h hexagram
+   p pentagram
+   + plus
+   . point
+   s square
+   * star
+   v down triangle
+   < left triangle
+   > right triangle
+   ^ up triangle
+   x x-mark