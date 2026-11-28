# EXAMPLE 10.19

Use a graphing calculator or spreadsheet to graph \( y = \frac{1}{2} \cos(3x + \pi) \).

![](bbox=[0.07, 0.13, 0.27, 0.25])

![](bbox=[0.07, 0.3, 0.27, 0.42])

![](bbox=[0.07, 0.47, 0.27, 0.59])

# SOLUTION

# Using a Calculator

Make sure that your calculator is in radian mode. Then, press Y= to enter the function you want to graph. Press the following sequence of keys:

```
0.5 COS 3 X,T,θ,n + 2ND π )
```

The calculator screen should look like the one shown in Figure 10.25a. (Note that we could have typed ( 1 ÷ 2 ) instead of 0.5.)

Press ZOOM 6 [6:ZStandard ] for the standard viewing window and you should obtain the graph shown in Figure 10.25b. Compare this graph to the one in Figure 10.15.

This graph is very difficult to see. We need to change the window settings. We know that the amplitude of this function is \(\frac{1}{2} = 0.5\) and that it has a period of \(\frac{2\pi}{3} \approx 2.09\). Press WINDOW and set the scale as follows: Xmin = \(-\frac{2\pi}{3}\), Xmax = \(\pi\), Xscl = \(\frac{\pi}{4}\), Ymin = -1, Ymax = 1, Yscl = 0.5. Why did we select these values for Xscl and Yscl? The x-values were selected to allow us to view two complete cycles of the graph. We selected Yscl = 0.5 to help us see where the highest and lowest values of the graph are. Now press GRAPH. The result is shown in Figure 10.25c.

# Using a Spreadsheet

The first step in graphing any equation is to make a table of values. Notice that the input values will be radian values, not degrees. This is the default setting for trigonometric functions in Excel.

The first decision to make concerns the x-values. What values do we use? Your answer may not be exactly what you want the first time, but if it is close you will be able to adjust the scale on the x-axis after the first sketch.

We know the amplitude of this function is \(\frac{1}{2} = 0.5\) and that it has a period of \(\frac{2\pi}{3} \approx 2.09\). Since the period is in \(\frac{\pi}{3}\), we should scale the axis in \(\frac{1}{6}\pi\), or \(\frac{1}{12}\pi\), depending on how many values we wish to use.

Look at Figure 10.25d. The first column will be the multiples of \(\frac{\pi}{12}\): 1, 2, 3, ..., 24. The second column will be the x-values; obtained by multiplying \(\frac{\pi}{12}\) by the number in Column A. In Cell B2 enter A2 * PI( ) / 12. This is a way to make filling in the x-values easier and quicker. Notice that \(\pi\) is entered as PI( ).

Next enter the function in Cell C2:

```
= 0.5 * COS ( 3 * B2 + PI( ) )
```

![](bbox=[0.3, 0.81, 0.56, 0.88])

![](bbox=[0.57, 0.81, 0.89, 0.88])