
### EXAMPLE 15.3 (Cont.)

d_9 = \sqrt{(450 - 400)^2 + (179 - 179)^2} = \sqrt{50^2 + (0)^2} = \sqrt{2500}

d_{10} = \sqrt{(500 - 450)^2 + (125 - 179)^2} = \sqrt{50^2 + (-54)^2} = \sqrt{5416}

d_{11} = \sqrt{(550 - 500)^2 + (95 - 125)^2} = \sqrt{50^2 + (-30)^2} = \sqrt{3400}

d_{12} = \sqrt{(600 - 550)^2 + (75 - 95)^2} = \sqrt{50^2 + (-20)^2} = \sqrt{2900}

Thus,

L = \sqrt{3229} + \sqrt{3125} + \sqrt{2725} + \sqrt{2536} + \sqrt{2500} + \sqrt{2536} + \sqrt{2600} + \sqrt{2501} + \sqrt{2500} + \sqrt{5416} + \sqrt{3400} + \sqrt{2900}

\approx 652.40

We will need about 652 linear feet of curbing.

The total volume of the curb will be \frac{36}{144} \times 652.40 \approx 163.10 \text{ ft}^3 \approx 6.04 \text{ yd}^3.

(b) An experienced crew operating a curb extrusion machine can cover 250-300 linear feet per day. You should budget for 2.5 days to get this curb installed.

If you are trying to approximate the length of a curve described by a function f, the process is somewhat easier since the y-values are given by f(x). Here the values of d_1, d_2, ..., d_{n-1} become

d_1 = \sqrt{(x_1 - x_0)^2 + (f(x_1) - f(x_0))^2}

d_2 = \sqrt{(x_2 - x_1)^2 + (f(x_2) - f(x_1))^2}

\vdots

d_n = \sqrt{(x_n - x_{n-1})^2 + (f(x_n) - f(x_{n-1}))^2}

### EXAMPLE 15.4

![](img/dc317dd5d49b1e251f8b6236a66beb18_753_0.png)

Find the length of the curve f(x) = 2x^3 - 10x^2 + 14x + 1 from x = 0 to x = 3.

**SOLUTION** We will use six line segments to approximate the length of this curve. If we pick the x-values of these endpoints equally spaced from x = 0 to x = 3 we have x0 = 0, x1 = 0.5, x2 = 1.0, ..., x6 = 3. The curve and the six segments are shown in Figure 15.6.

The approximate length is L = d1 + d2 + d3 + ... + d6 where

d_1 = \sqrt{(x_1 - x_0)^2 + (f(x_1) - f(x_0))^2} = \sqrt{(0.5 - 0)^2 + (5.75 - 1)^2} = \sqrt{22.8125}

d_2 = \sqrt{(x_2 - x_1)^2 + (f(x_2) - f(x_1))^2} = \sqrt{(1.0 - 0.5)^2 + (7 - 5.75)^2} = \sqrt{1.8125}

\vdots

d_6 = \sqrt{(x_6 - x_5)^2 + (f(x_6) - f(x_5))^2} = \sqrt{(3.0 - 2.5)^2 + (7 - 4.75)^2} = \sqrt{5.3125}

Thus,

L = \sqrt{22.8125} + \sqrt{1.8125} + \sqrt{0.8125} + \sqrt{1.8125} + \sqrt{0.3125} + \sqrt{5.3125}

\approx 11.23

The graph of f(x) = 2x^3 - 10x^2 + 14x + 1 from x = 0 to x = 3 is about 11.23 units long.

## SLOPE

As we have discussed before, the slope of a line measures the steepness of the line. The slope also indicates whether, as values of x increase, a line is rising (positive slope), falling (negative slope), or constant (slope of 0). A formula for determining the slope of the line through two points follows.

### SLOPE OF A LINE

If a line through two points P_1(x_1, y_1) and P_2(x_2, y_2) is not vertical, then the slope, m, of this line is

m = \frac{y_2 - y_1}{x_2 - x_1}

All lines except vertical lines have a slope. The slope of a vertical line is undefined. The slope of a horizontal line is 0.

### EXAMPLE 15.5

What is the slope of the line through the points A(2, -5) and B(-4, 7)?

**SOLUTION**

m = \frac{7 - (-5)}{-4 - 2} = \frac{7 + 5}{-4 - 2} = \frac{12}{-6} = -2

Any line that is not parallel to the x-axis must eventually cross the x-axis. The angle measure in a positive direction from the x-axis to a line is called the angle of inclination of the line. The inclination of a line parallel to the x-axis is defined as 0. The inclination provides us with an alternative definition for the slope. If \alpha is the inclination that a line makes with the x-axis, as shown in Figures 15.7a and 15.7b, then the slope is

m = \tan \alpha, \quad 0^\circ \le \alpha < 180^\circ \quad \text{or} \quad 0 \le \alpha < \pi

Of course, since \tan 90^\circ and \tan \frac{\pi}{2} are undefined, the inclination of a vertical line is undefined.

**NOTE** Many technical areas have their own terms that refer to the slope of a line or surface. For example, construction workers talk about the pitch of a roof, truck drivers refer to the grade of a hill, and, in some fields, declination refers to a line with negative slope.

![](img/dc317dd5d49b1e251f8b6236a66beb18_755_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_755_1.png)

### EXAMPLE 15.6

What is the slope of a line with an inclination of (a) 30°, (b) 0.85 rad, and (c) 115°?

**SOLUTIONS**

- (a) \( m = \tan 30^\circ \approx 0.5773503 \)
- (b) \( m = \tan 0.85 \text{ rad} \approx 1.1383327 \)
- (c) \( m = \tan 115^\circ \approx -2.1445069 \)

### EXAMPLE 15.7

The line in Example 15.5 has a slope of -2. What is the angle of inclination of this line?

**SOLUTION**

\( m = \tan \alpha = -2 \text{ so } \alpha = \tan^{-1}(-2) \approx 116.56505^\circ \)

[If you used a calculator, \(\tan^{-1}(-2) \approx -63.43498^\circ\). To obtain the inclination, you need to add \(180^\circ\), since the inclination must be between \(0^\circ\) and \(180^\circ\), with the result \(180^\circ + (-63.43498^\circ) = 116.56505^\circ\).]

If two lines are parallel, they have the same inclination, and so parallel lines have the same slope. If two lines are perpendicular, they intersect at a \(90^\circ\) angle. This means that their inclinations must differ by \(90^\circ\). It also means that the slope of one of these lines is the negative reciprocal of the other.

### SLOPES OF PERPENDICULAR LINES

If \(m_1\) is the slope of a line and \(m_2\) is the slope of a line perpendicular to the first line, then

\( m_1 = -\frac{1}{m_2} \)

This can also be written as \(m_1 m_2 = -1\).

**CAUTION** The above rule does not apply if one of the lines is horizontal because the other line would then be vertical and would not have a slope.

### EXAMPLE 15.8

What is the slope of a line that is perpendicular to a line with a slope of -2?

**SOLUTION** If m1 = -2, then the slope of the perpendicular line is m2 = -1/-2 = 1/2.

In Chapter 6, we introduced several formulas for the equation of a line. If b represents the y-intercept of a line, then the line crosses the y-axis at the point (0, b). If the slope of this line is m, then the slope-intercept form for the equation of a line is

$y = mx + b$

### EXAMPLE 15.9

Write an equation for a line that has a slope of 1/4 and a y-intercept of 5.

**SOLUTION** We have m = 1/4 and b = 5, so y = 1/4 x + 5. Writing this without fractions, we get 4y = x + 20.

### EXAMPLE 15.10

What are the slope and y-intercept of the line 4x + 6y - 3 = 0?

**SOLUTION** We need to rewrite this equation in the form y = mx + b:

4x + 6y - 3 = 0

6y = -4x + 3

y = -4/6 x + 3/6

y = -2/3 x + 1/2

The slope is -2/3 and the y-intercept is 1/2.

If you know the slope of a line is m and P(x1, y1) is a point on the line, then the equation for the line can be written in the point-slope form for the equation of a line:

$y - y_1 = m(x - x_1)$

### EXAMPLE 15.11

What is the equation of the line through the point (2, -3) and with a slope of 5?

**SOLUTION** In this example, x1 = 2, y1 = -3, and m = 5. Substitute these values into the equation y - y1 = m(x - x1):

y - (-3) = 5(x - 2)

y + 3 = 5x - 10

y = 5x - 13

Every straight line can be written in the general form for the equation of a line. This form is represented by the equation:

Ax + By + C = 0

where A, B, and C represent constants and A and B are not both 0.

### EXAMPLE 15.12

What are the slope and intercepts of the line 4x + 3y - 24 = 0?

**SOLUTION**

We know that the intercepts are the points where the line crosses the axes. The line crosses the x-axis at (a, 0) and the y-axis at (0, b).

If we let y = 0, we then get x = 6, and if x = 0, then y = 8; so the x-intercept is (6, 0) and the y-intercept is (0, 8). We will use these two points to determine the following slope:

m = \frac{8 - 0}{0 - 6} = \frac{8}{-6} = -\frac{4}{3}

The three forms for the equation of a line are summarized in the following box.

![](img/dc317dd5d49b1e251f8b6236a66beb18_757_0.png)

### DIFFERENT FORMS FOR THE EQUATION OF A LINE

If a line has a slope of m, a y-intercept of (0, b), and P(x1, y1) is a point on the line, then the equation for the line can be written in any of these three forms:

| Type of Equation | Equation for Line |
|---|---|
| Point-slope form | $y - y_1 = m(x - x_1)$ |
| Slope-intercept form | $y = mx + b$ |
| General form | $Ax + By + C = 0$ |

![](img/dc317dd5d49b1e251f8b6236a66beb18_757_1.png)

## APPLICATION BUSINESS

### EXAMPLE 15.13

A mechanic charges $96 for a job that takes 2 h to finish and $135 if the job is completed in 5 h. (a) Find a linear equation that describes how much the mechanic should charge for a job of x hours. (b) Use your equation to determine how much should be charged for a job that takes 7 h 15 min.

**SOLUTIONS**

(a) We begin by thinking of the given information as points on a line. We give each point as an ordered pair of the form (x, C), where x represents the number of hours a job takes to complete and C stands for the amount the mechanic charges for this job.

A 2-h job with a charge of $96 can be thought of as the point (2, 96), and the 5-h job as the point (5, 135). From this information we determine that the slope of this line is
