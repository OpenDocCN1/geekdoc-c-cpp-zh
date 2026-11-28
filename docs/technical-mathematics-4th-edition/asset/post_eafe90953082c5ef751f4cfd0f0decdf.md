
## CHAPTER 5 TEST

- 1. Convert 50° to radians.
- 2. Convert \(\frac{4\pi}{7}\) to degrees.
- 3. (a) In what quadrant is a 237° angle?
  - (b) Give the reference angle for a 237° angle.
- 4. The point (-5, 12) is on the terminal side of an angle \(\theta\) in standard position. Give the six trigonometric functions of this angle.
- 5. If angle \(\theta\) is at vertex A of right \(\Delta ABC\) with sides \(a = 9\) and \(c = 23.4\), then determine
  - (a) \(\sin \theta\)
  - (b) \(\tan \theta\)
- 6. If \(\cot \theta = \frac{6.75}{30}\), then determine
  - (a) \(\tan \theta\)
  - (b) \(\sin \theta\)
- 7. Determine each of the indicated values:
  - (a) \(\sin 53^\circ\)
  - (b) \(\tan (-112^\circ)\)
  - (c) \(\sec 127^\circ\)
  - (d) \(\cos 4.2\)
- 8. Find, to the nearest tenth of a degree, all angles \(\theta\), where \(0^\circ \le \theta < 360^\circ\), with the given function.
  - (a) \(\tan \theta = 1.2\)
  - (b) \(\sin \theta = -0.72\)
- 9. A guy wire for a tower is anchored to the ground 135 ft from the base of the tower. The wire makes an angle of 53° with the level ground. How high up the tower is the wire attached?
- 10. The drive speed of a computer hard disk drive is 3,600 rpm. How many radians does it rotate in 1 s?

## SYSTEMS OF LINEAR EQUATIONS AND DETERMINANTS

![](img/dc317dd5d49b1e251f8b6236a66beb18_321_0.png)

Cell phones have become a necessary part of our everyday and working lives. How can you determine which cell phone plan is best for you? In this chapter we will look at ways systems of linear equations can help you make a better decision.

Many technical problems require us to consider the effects of several conditions and variables simultaneously. We often need to use more than one equation to show how these variables are related. When this happens, we need to find the solutions that satisfy all of these equations.

For example, in order to determine how many computers can be made using several parts, we have to consider how many of each part is available and the number needed for each computer.

In Chapter 2, we introduced the idea of solving equations. In Chapter 4 we showed how we could use graphs to help find an equation's roots. In this chapter, we will use our algebraic skills to solve linear equations and to solve systems of two or more linear equations.

## OBJECTIVES

### AFTER COMPLETING THIS CHAPTER, YOU WILL BE ABLE TO:

- Find the slope of a line from the equation or from two points on the line.
- Find the intercepts and graph a line given its equation.
- Identify the numerical value as well as the units for the slope of a linear relationship.
- Find the equation of the line of best fit from a data set using an intuitive procedure.
- Find an approximate graphical solution to a system of two equations.
- Solve a system of two equations using algebraic procedures.
- Use technology to solve a system of equations.
- Write a system of equations to describe a given application and solve those equations.

## 6.1 LINEAR EQUATIONS

You may remember that a linear equation is the equation of a straight line. In general, an equation is a linear equation if each term contains only one variable, to the first power, or the term is a constant.

**EXAMPLE 6.1** The equation 4x + 5 = 25 is a linear equation in one variable, x. We learned how to solve this equation in Chapter 2. The solution is x = 5.

**EXAMPLE 6.2** The equation 4x - 5y = 3 is a linear equation in two variables, x and y. We learned how to solve this equation in Chapter 4. The solution to this equation is all the points that are on the line \(y = \frac{4}{5}x - \frac{3}{5}\).

**EXAMPLE 6.3** The equation 9x + 2y - 7z = 4 is a linear equation in three variables x, y, and z. We have not learned how to solve an equation of this type.

A linear equation can have any number of variables. The previous examples show linear equations in 1, 2, and 3 variables. But, a linear equation could just as easily have 4 or 14 variables.

In Chapter 4, we found that the slope of a line that went through two points \((x_1, y_1)\) and \((x_2, y_2)\) was given by the formula \(m = \frac{y_2 - y_1}{x_2 - x_1}\). The slope tells us how steep the line is and whether the line is rising or falling.

### POINT-SLOPE EQUATION OF A LINE

If we know the slope of a line and we know one of the points on that line, we can then determine an equation for the line. Any point on the line is of the form \((x, y)\). Suppose we know that a specific point \((x_1, y_1)\) is on the line and that the slope of the line is \(m\). (See Figure 6.1) From the equation for the slope we know that

![](img/dc317dd5d49b1e251f8b6236a66beb18_323_0.png)

\(m = \frac{y - y_1}{x - x_1}\) or \(m(x - x_1) = y - y_1\)

Rewriting this equation gives us the point-slope form of a linear equation.

### THE POINT-SLOPE FORM OF A LINEAR EQUATION

If \((x_1, y_1)\) is a point on a line and the slope of the line is \(m\), then \(y - y_1 = m(x - x_1)\) is known as the **point-slope equation** of a straight line.

### EXAMPLE 6.4

Find the equation of the line through the point (4, 5) with a slope of \(\frac{2}{3}\).

**SOLUTION** We are told that the slope is \(\frac{2}{3}\) and that a point on the line is (4, 5). So we have \(m = \frac{2}{3}\), \(x_1 = 4\), and \(y_1 = 5\). Putting these values in the point-slope form of a linear equation, we get \(y - 5 = \frac{2}{3}(x - 4)\).

### EXAMPLE 6.5

Find the equation of the line through the points (2, 3) and (5, 9).

**SOLUTION** We are not given the slope, but since we have two points we can find it. The slope is
\(m = \frac{9 - 3}{5 - 2} = \frac{6}{3} = 2\).
The point (2, 3) is on the line, so we can let \(x_1 = 2, y_1 = 3\), and using the point-slope equation of a line, we get \(y - 3 = 2(x - 2)\).
We do not have to use the point (2, 3). We can use any known point on the line. If we had used the point (5, 9), then \(x_1 = 5, y_1 = 9\), and we would get the equation
\(y - 9 = 2(x - 5)\)
We can show that this is equivalent to the previous equation.

### SLOPE-INTERCEPT EQUATION OF A LINE

We learned in Chapter 4 that the y-intercept is the point where the graph crosses the y-axis. The x-coordinate of this point is 0, and if the y-intercept is at b, then the point (0, b) is on the line, as shown in Figure 6.1. If the slope of the line is m, then y - b = m(x - 0). This simplifies to the following equation.

### THE SLOPE-INTERCEPT FORM OF A LINEAR EQUATION

The slope-intercept form of the equation for a line is
\(y = mx + b\)
where m is the slope and b is the y-intercept.

Notice that you can easily tell the slope and the y-intercept by looking at a linear equation written in the slope-intercept form.

### EXAMPLE 6.6

Find the equation of the straight line with a slope of -7 and a y-intercept of 4.

**SOLUTION** Here m = -7 and b = 4. Using the slope-intercept form, we get y = -7x + 4.

### EXAMPLE 6.7

What are the slope and y-intercept of the line 2x - 5y - 10 = 0?

**SOLUTION** If we solve this equation for y, it will then be in the slope-intercept form of the line. We can then determine the answers by looking at the equation for the line.
2x - 5y - 10 = 0
-5y = -2x + 10
\(y = \frac{2}{5}x - 2\)
This is now in the slope-intercept form for the line, y = mx + b. The coefficient of x is the slope and the constant is the y-intercept. So the slope, m, is \(\frac{2}{5}\) and the y-intercept, b, is -2.

If we wanted to graph the line in Example 6.7, we would need a second point. Select a value for x and solve for y. For example, if x = 10, then \(y = \frac{2}{5}(10) - 2 = 4 - 2 = 2\). So, the point (10, 2) is on this line.

Sometimes the easiest point to use is the y-intercept. Use the idea of slope as rise/run, and, from the y-intercept (0, -2), “run” 5 units to the right to x = 5 and then “rise” 2 units upward to y = -2 + 2 = 0. This gives the point (5, 0), which is also on the line.

> HINT If you use the idea of slope as rise/run you should always “run” to the right. Then, if the slope is positive, “rise” upward, or, if the slope is negative, “rise” downward.

We could also let y = 0 and find the x-intercept. From the original equation, 2x - 5y - 10 = 0, we have 2x - 5(0) - 10 = 0 or 2x - 10 = 0 or x = 5. This means that the point (5, 0) is also on this line. Plotting these points and drawing the line through them produces the graph in Figure 6.2.

![](img/dc317dd5d49b1e251f8b6236a66beb18_325_0.png)

### USING THE ANGLE OF THE LINE

We now use our knowledge of trigonometry to measure the angle of a line in order to complete the methods for finding the equation of a line.

Look at the two lines pictured in Figure 6.3. Line A intersects the x-axis at an angle of α, and line B intersects the x-axis at an angle of β. Together, a point on the line and the angle completely describe a line. Imagine one of the lines pivoting around the y-intercept. As the angle changes, the slope changes. There must be a relationship between the angle and the slope. What is it?

![](img/dc317dd5d49b1e251f8b6236a66beb18_325_1.png)

Trigonometry has the answer. Look at the right triangle shown in Figure 6.4. The vertices of the triangle are named A, B, and C, with a 90° angle at C. The legs of the triangle (the two shorter sides) are AC and BC, and the hypotenuse (the longest side and the one opposite the 90° angle) is AB. The angle at A is labeled α and its tangent is defined as the ratio BC/AC. From Chapter 5 we know that tan A = BC/AC.

Look at the tangent ratio and the ratio BC/AC. They should look familiar. The tangent ratio is the slope of the line that contains the hypotenuse AB.

![](img/dc317dd5d49b1e251f8b6236a66beb18_325_2.png)

The one difficulty comes in using the correct angle, since any line makes four angles when it crosses another line. Look at Figure 6.3. The angles marked α and β are the best ones to use: the ones that make an acute angle formed by the line and the positive x-axis. We measure these angles according to the direction the positive x-axis is rotated to reach the other side of the angle. Tradition says that a counter-clockwise rotation is in a positive direction and a clockwise turn is a negative direction. Thus, in Figure 6.3, α is a positive angle and β is a negative angle.
