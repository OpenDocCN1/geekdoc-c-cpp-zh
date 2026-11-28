# USING A CALCULATOR OR SPREADSHEET TO GRAPH POLAR EQUATIONS

You can use a graphing calculator, spreadsheet, or a computer to help you graph many of these curves. We will describe how it is done using a graphics calculator. As before, we will use a TI-86 for these examples.

# EXAMPLE 10.47

Use a TI-83 or TI-84 graphing calculator to graph r = sin² 3θ.

# SOLUTION

First, put your calculator in polar mode. On a TI-83 or TI-84 this is done by pressing MODE ▼ ▼ ▼ ▶ ▶ ENTER. When you have finished, the screen on a TI-83 or TI-84 should look like the one shown in Figure 10.64a.

Press WINDOW to set the size of the viewing window. The function r = sin² 3θ has a period of 2π, so it will take no more than from θ = 0 to θ = 2π to completely sketch this graph, so set θMin = 0, θMax = 2π, and θstep = π/24. Since the function has an amplitude of 1, a window of [-1.5, 1.5] × [-1, 1] should be right. You are now ready to enter the function into the calculator.

Now press Y=. On the first line, enter the right-hand side of the parametric equation for r.

```
( SIN 3 X,T,θ,n ) ) x²
```

Remember, that sin² θ is entered into a calculator or computer as (sin θ)². Did you notice that pressing the X,T,θ,n placed a θ on the screen? The result in displayed in Figure 10.64b. Now press GRAPH and you should see the result in Figure 10.64c.

![](bbox=[0.111, 0.574, 0.273, 0.694])

![](bbox=[0.352, 0.561, 0.592, 0.694])

![](bbox=[0.672, 0.561, 0.912, 0.694])

# EXAMPLE 10.48

Use a spreadsheet to graph r = sin² 3θ.

# SOLUTION

To graph polar equations in Excel, we will plot the points (x, y) where x = r cos θ and y = r sin θ. The table of values include the multiplier (in Column A), θ (in Column B), r (in Column C), x (in Column D), and y (in Column E). For your benefit, Row 2 of Figure 10.65a shows the formulas used in Row 3.

The function r = sin² 3θ has a period of 2π, so use values of θ from 0 to 2π and increment θ in steps of π/24. Notice that the function for r (shown in Cell C2), is written in the form (sin(3θ))². The graph that results is shown in Figure 10.65b.