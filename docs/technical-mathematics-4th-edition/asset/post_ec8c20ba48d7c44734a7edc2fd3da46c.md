
and \( V_{C_{\max}} = 130 \) V, graph the instantaneous voltage curves for the capacitance, inductance, resistance, and applied voltage, and determine the phase angle.

- 25. **Medical technology** An x-ray is described by the equation \( y = 10^{-10} \sin(2\pi \times 10^{18} t + \pi) \) where \( y \) is in meters and \( t \) is in seconds. (a) Determine the period and amplitude of this x-ray. (b) Sketch one cycle of this function. Make sure that you label the axes correctly.

- 26. **Ecology** The population of a certain species of animal in a region can be determined at any given time by the equation \( P = 25{,}000 + 7{,}250 \cos\left(\frac{\pi}{12} t\right) \) where \( P \) is the population after \( t \) months. (a) What are the maximum and minimum sizes in the population? (b) What is the population after 1 year? (c) What is a reasonable viewing window for a graph of this function on your calculator? (d) Graph this function for a 3-year period.

### [IN YOUR WORDS]

- 27. You may have had difficulty using a graphing calculator, spreadsheet, or computer graphing software to obtain a graph of the x-ray in Exercise 25. Explain why the calculator or software may have caused this problem.

- 28. Write a word problem in your technology area of interest that requires you to use a trigonometric function. On the back of the sheet of paper, write your name and explain how to solve the problem. Give the problem you wrote to a friend and let him or her try to solve it. If your friend has difficulty understanding or solving the problem, or disagrees with your solution, make any necessary changes in the problem or solution. When you have finished, give the revised problem and solution to another friend and see if he or she can solve it.

- 29. Write a word problem in your technology area of interest that requires you to use a trigonometric function different from the one you used in Exercise 28. Follow the same procedures described in Exercise 28 for writing, sharing, and revising your problem.

## 10.6 PARAMETRIC EQUATIONS

Graphing an equation in terms of two variables \( x \) and \( y \) is often done by setting up a table of values. We usually select a value for \( x \) or \( y \) and solve for the other variables. In the case of a function such as \( y = x^2 \) or \( y = x^3 + 2x \), this has not been a problem. We have had difficulty with equations that were not functions, such as \( x^2 + y^2 = 9 \).

### PARAMETRIC EQUATIONS

One solution is to rewrite this equation by expressing \( x \) and \( y \) as functions of a third variable, called a *parameter*. These equations are called *parametric equations*.

### EXAMPLE 10.30

Describe and sketch the curve represented by the parametric equations:

\( x = 2t, \quad y = t^2 - 4 \)

![](img/dc317dd5d49b1e251f8b6236a66beb18_555_0.png)

Figure 10.45

SOLUTION The parameter for these equations is \( t \). We will set up a table of values for \( t \), \( x \), and \( y \). The graph is shown in Figure 10.45. We connect the points in order indicated by the arrows in Figure 10.45.

| t | -4 | -3 | -2 | -1 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|---|
| x | -8 | -6 | -4 | -2 | 0 | 2 | 4 | 6 | 8 |
| y | 12 | 5 | 0 | -3 | -4 | -3 | 0 | 5 | 12 |

Does the curve look familiar? It looks very much like some of the equations that we graphed earlier. It is possible to eliminate the parameter and write the equation in rectangular form. In these two equations, since \( x = 2t \), then \( t = x/2 \). Substituting this value for \( t \) in the equation \( y = t^2 - 4 \), we get \( y = \frac{x^2}{4} - 4 \) or \( y = \frac{1}{4}x^2 - 4 \).

When eliminating the parameter, you must be very careful about the domain. Consider the following example.

### EXAMPLE 10.31

Describe and sketch the curve represented by the parametric equations \( x = 3\cos t \) and \( y = \cos 2t \).

![](img/dc317dd5d49b1e251f8b6236a66beb18_555_1.png)

Figure 10.46

SOLUTION We will set up a table of values for \( t \), \( x \), and \( y \):

| t | 0 | π/6 | π/4 | π/3 | 5π/12 | π/2 | 7π/12 | 2π/3 | 3π/4 | 5π/6 | π | 7π/6 | 5π/4 | 4π/3 | 11π/6 | 3π/2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| x | 3 | 2.6 | 2.1 | 1.5 | 0 | -1.5 | -2.1 | -2.6 | -3 | -2.6 | -2.1 | -1.5 | 0 | 1.5 | 0 |  |
| y | 1 | 0.5 | 0 | -0.5 | -1 | -0.5 | 0 | 0.5 | 1 | 0.5 | 0 | -0.5 | -1 |  |  |  |

Notice that these values begin to repeat once we get to \( t = \pi \). The sketch of this curve is shown in Figure 10.46. Again, we get a shape similar to the one in Example 10.29, except that the curve does not continue in this direction. It oscillates back and forth. Using techniques we will develop later, we can eliminate the parameter to form the rectangular equation \( y = \frac{2x^2}{9} - 1 \), where \( -3 \le x \le 3 \). Notice the restriction on the domain of \( x \).

A simpler example demonstrating how the domain is often restricted when parametric equations are written in the rectangular form is shown by the next example.

### EXAMPLE 10.32

Describe and sketch the curve represented by the parametric equations \( x = t^2 \) and \( y = 2t^2 \).

SOLUTION Since \( x = t^2 \) and \( y = 2t^2 \), we see that the rectangular form is \( y = 2x \). This is the equation of a straight line. Notice, however, that for all values of \( t \), \( x \ge 0 \) and \( y \ge 0 \). The graph formed by these parametric equations is shown in Figure 10.47 as a solid line. The remainder of the curve \( y = 2x \) is indicated by the dashed line.

![](img/dc317dd5d49b1e251f8b6236a66beb18_556_0.png)

### LISSAJOUS FIGURES

When the parametric equations of a point describe simple harmonic motion, the resulting curve is called a Lissajous figure. When voltages of different frequencies are applied to the vertical and horizontal plates of an oscilloscope, a Lissajous figure results.

### EXAMPLE 10.33

Sketch the graph of the parametric equations \( x = \cos t \) and \( y = \sin 3t \). **SOLUTION** The Lissajous curve for these parametric equations is shown in Figure 10.48.

![](img/dc317dd5d49b1e251f8b6236a66beb18_556_1.png)

Examine the Lissajous figure in Figure 10.48. There are three loops along the top edge of the figure and one loop along the side. This is a ratio of 3:1. Now look at the frequencies of the parametric equations that generated this curve. The frequency of \( x = \cos t \) is \( \frac{1}{2\pi} \) and the frequency of \( y = \sin 3t \) is \( \frac{3}{2\pi} \). The ratio of the frequencies is 3:1. In Exercise Set 10.6 we will predict the number of loops on the top and side from the parametric equations and then graph the curve. While this is only an exercise in this text, it is a technique that can be used to calibrate signal generators.

![](img/dc317dd5d49b1e251f8b6236a66beb18_556_2.png)

### USING A CALCULATOR TO GRAPH PARAMETRIC EQUATIONS

Before you can use a graphing calculator to draw the graphs of parametric equations, you need to put the calculator in parametric mode. On a TI-83 or TI-84 this is done by pressing MODE [arrows] ENTER. The screen on a TI-83/84 should look like the one shown in Figure 10.49.

### EXAMPLE 10.34

Use a graphing calculator to sketch the curve represented by the parametric equations \( x = 2t \) and \( y = t^2 - 4 \). **SOLUTION** These are the same parametric equations we graphed in Example 10.30. We will use the following table from that example to help graph these equations.

| t | -4 | -3 | -2 | -1 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|---|---|---|
| x | -8 | -6 | -4 | -2 | 0 | 2 | 4 | 6 | 8 |
| y | 12 | 5 | 0 | -3 | -4 | -3 | 0 | 5 | 12 |

### EXAMPLE 10.34 (Cont.)

To enter the window settings, first press WINDOW. On a TI-83 or TI-84, you are asked first for Tmin, Tmax, and Tstep. Based on the table, we will let Tmin = -4 and Tmax = 4. The value of Tstep determines how much the value of \( t \) should be increased before calculating new values for \( x \) and \( y \). We will pick Tstep = 0.5. You may want to try different values. Based on this table, let Xmin = -8, Xmax = 8, Xscl = 1, Ymin = -4, Ymax = 12, and Yscl = 1.

Now press [Y=]. On the first line, enter the right-hand side of the parametric equation for \( x \). Press 2nd [X,T,θ,n]. Notice that pressing the [X,T,θ,n] key put a T on the screen.

Next, enter the parametric equation for \( y \). Press [ENTER] to move the cursor to the line labeled Y1T and press the key sequence [X,T,θ,n] x² - 4. The result is displayed in Figure 10.50a. Now press [GRAPH] and you should see the result in Figure 10.50b.

![](img/dc317dd5d49b1e251f8b6236a66beb18_557_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_557_1.png)

Figure 10.50a

Figure 10.50b

### EXAMPLE 10.35

Use a graphing calculator to sketch the curve represented by the parametric equations \( x = 2\cos t \) and \( y = \sin t \).

![](img/dc317dd5d49b1e251f8b6236a66beb18_557_2.png)

Figure 10.51

SOLUTION Because the periods of sin and cos are \( 2\pi \), we will let Tmin = 0, Tmax = 6.3, and Tstep = 0.1. Since the range of \( x = 2\cos t \) is \([-2, 2]\), we choose Xmin = -2, Xmax = 2, and Xscl = 1. The range of \( y = \sin t \) is \([-1, 1]\). We let Ymin = -1.5, Ymax = 1.5, and Yscl = 1. Now press [Y=] and enter the parametric equations by pressing

```
2 [COS] [X,T,θ,n] ) [ENTER]
```

```
[SIN] [X,T,θ,n] ) [GRAPH]
```

The result is displayed in Figure 10.51.

### Using a Spreadsheet to Graph Parametric Equations

### EXAMPLE 10.36

Use a spreadsheet to sketch the curve represented by the parametric equations \( x = 2t \) and \( y = t^2 - 4 \).

SOLUTION Graphing parametric equations using a spreadsheet is relatively easy.

Create three columns, one for \( t \), one for \( x \), and one for \( y \). Next enter the values for \( t \) from -4 to 4 by one, enter the equation for \( x \) in Cell B2, as shown in Figure 10.52a, and enter the equation for \( y \) in Cell C2 as shown in Figure 10.52b. Copy the two equations and graph the result using Columns B and C as your source data. You should get a graph like the one in Figure 10.52c.
