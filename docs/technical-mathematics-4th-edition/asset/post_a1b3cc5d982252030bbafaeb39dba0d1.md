

## EXAMPLE 4.68

Use a spreadsheet to rework the following parts of Example 4.60.

- (a) Sketch the graph of \( C(m) = \frac{50}{m^2 + 4} \), \( m \ge 0 \).

- (b) Use the graph and your calculator to estimate how far you are from the factory if the concentration of the pollutant is 3.08 ppm.

## SOLUTION

- (a) To sketch the graph, we replace \( C(m) \) with \( y \) and construct a table of values as shown in Figure 4.43a.

- (b) We want to know when the concentration of the pollutant is 3.08 ppm. This means we need to know the value of \( x \) when \( y = 3.08 \). One way to do that is to change the initial value and increment once until a \( y \)-value of 3.08 appears. The tables in Figure 4.43b show those steps. Once again, we conclude that the pollutant was collected about 3.5 miles from the factory.

A second way to find the value of \( x \) that will make \( y = 3.08 \) is to use Goal Seek. (The directions for using Goal Seek are in the Excel Help menu.) Figures 4.43c and 4.43d show two of the steps that use Goal Seek to find the solution. Using Goal Seek we see that \( m \approx 3.497576 \) gives a value of \( C(m) \approx 3.08 \).

![](img/dc317dd5d49b1e251f8b6236a66beb18_261_0.png)

Figure 4.43a

![](img/dc317dd5d49b1e251f8b6236a66beb18_261_1.png)

Figure 4.43b

![](img/dc317dd5d49b1e251f8b6236a66beb18_262_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_262_1.png)

## EXERCISE SET 4.6

In Exercises 1–26 graph each of these functions with a computer spreadsheet. Compare the spreadsheet graph with the graph you made of the same functions in Section 4.4.

- 1. \( y = x \)
- 2. \( y = 2x \)
- 3. \( y = -3x \)
- 4. \( y = \frac{1}{3}x + 3 \)
- 5. \( y = -4x + 2 \)
- 6. \( x + y = 2 \)
- 7. \( x - y = 2 \)
- 8. \( 2x + y = 1 \)
- 9. \( 3x - 6y = 9 \)
- 10. \( 3x - 6y = -6 \)
- 11. \( y = x^2 \)
- 12. \( y = x^2 + 3 \)
- 13. \( y = x^2 - 2 \)
- 14. \( y = x^2 + 2x + 1 \)
- 15. \( y = x^2 - 6x + 9 \)
- 16. \( y = -x^2 + 2 \)
- 17. \( y = \frac{1}{x} \)
- 18. \( y = \frac{1}{x + 3} \)
- 19. \( y = x^3 \)
- 20. \( y = \sqrt{x} \)
- 21. \( y^2 + x^2 = 25 \) (HINT: Solve for \( y \), then graph two equations.)
- 22. \( y = \sqrt{25 - x^2} \)
- 23. \( y = |x + 2| \)
- 24. \( \frac{x^2}{4} + \frac{y^2}{9} = 1 \) (HINT: Solve for \( y \), then graph two equations.)
- 25. \( \frac{x^2}{4} - \frac{y^2}{9} = 1 \) (HINT: Solve for \( y \), then graph two equations.)
- 26. \( y = x^3 - x^2 \)

The equations in Exercises 27–44 all have at least one root between –10 and 10. Write each equation in the form \( y = f(x) \). Use a spreadsheet to graph each equation to find the approximate value of the roots.

- 27. \( 2x + 7 = 0 \)
- 28. \( 4x - 9 = 0 \)
- 29. \( x^2 - 16 = 0 \)
- 30. \( 20 - 4x^2 = 0 \)
- 31. \( x^2 = 7x \)
- 32. \( x^2 = 3x - 2 \)
- 33. \( x^2 = 5x + 6 \)
- 34. \( 4x^2 + 3x - 4 = 0 \)
- 35. \( 10x^2 + 18x = 9 \)
- 36. \( x^4 + 5x^3 + 4x^2 - 5x - 6 = 0 \)
- 37. \( \sqrt{x + 4} = 0 \)
- 38. \( \sqrt{x - 1.4} = 0 \)
- 39. \( \sqrt{x + 1} = 2 \)
- 40. \( \sqrt{5 - x} = 3 \)
- 41. \( \frac{x}{x - 1} = 3 \)
- 42. \( \frac{x}{x + 3} = -5 \)
- 43. \( \frac{x}{x + 3} = 5 - x^2 \)
- 44. \( \frac{x^2 + 3}{x - 2} = x^2 - 3 \)

## 4.7 INTRODUCTION TO MODELING

We are not always given a function or an equation and asked to use it. Instead, we collect some data and have to interpret it. The first step is to organize the data in a list or table. Next, graph the points and use a calculator, computer program, or spreadsheet to draw a curve through the points. The points seldom lie on a “nice” curve. You can connect the points using a series of line segments in what is called a broken line graph.

A broken line graph makes the graph easier to see but is not very useful. If at all possible we want to develop a model for the data. A model is a function that comes close to going through the data points. It may not go through them all—in fact it may not go through any of them—but it comes the closest of any given type of function. Determining these models uses a technique known as regression, and until it was built into calculators it was very difficult to do.

## A LOOK TO THE FUTURE

The next example will show a plot of some data, a broken line graph for that data, and one model that seems to fit the data. We will use that model to predict an outcome that is not in the table. This example is intended as a demonstration of what we will be doing later in this section and later in the book.

## APPLICATION BUSINESS

## EXAMPLE 4.69

Table 4.3 gives the annual domestic fuel consumption, in billion gallons, of all motor vehicles in the United States for selected years from 1970 through 1999.

| Year | 1970 | 1975 | 1980 | 1985 | 1990 | 1995 | 2000 | 2005 |
|---|---|---|---|---|---|---|---|---|
| Fuel consumption (billion gallons) | 92.3 | 109.0 | 115.0 | 121.3 | 130.8 | 143.8 | 162.5 | 174.8 |

- (a) Plot the points.
- (b) Connect the points to form a broken line graph.
- (c) Determine a regression curve that will fit the data.
- (d) Use the regression curve to determine the fuel consumption in 1998 and 2000.

## SOLUTIONS:

### Using a calculator:

- (a) We first enter the data into the calculator as two lists. Press STAT 4 2nd L1, 2nd L1 ENTER to clear lists L1 and L2 in the calculator. Then press 1 [EDIT]. Place the independent variable, in this case the years, in the L1 column and place the dependent variable, the fuel consumption, in the L2 column. When you are finished, the result should look like Figure 4.44a. The first two rows in each column cannot be seen. We used 70 for 1970, 75 for 1975, and so on with 100 for the year 2000. Note that the entry for 1970 is 92.3. The fuel data is given in billion gallons, so 92.3 represents 92,300,000,000 gallons. If you do these transformations of the data, you must be sure to indicate that fact when you write the linear equation and also when you use the equation to make predictions.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_0.png)

To graph these data, we use the statistical plotting feature of the calculator. First press [Y=] and delete any functions that are listed. Next, we press 2nd Y= [STAT PLOT]. The result, shown in Figure 4.44b, lists three possible plot screens. Press ENTER or 1 to select the first plot screen. The result is shown in Figure 4.44c.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_1.png)

There are several plot types. The first is the scatter plot. When it is selected, as shown in Figure 4.44c, and the data in Table 4.3 is plotted using the zoom setting 9:ZoomStat, we obtain the result in Figure 4.44d.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_2.png)

- (b) Change the plot type to the second plot type. This one connects the dots. When this is plotted, you obtain the broken line graph in Figure 4.44e.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_3.png)

- (c) A cubic regression that fits this data is \( C(t) \approx 0.0016t^3 - 0.3989t^2 + 34.5959t - 926.65 \) billion gallons, \( t \) years after 1900. When the actual regression equation produced by the calculator is graphed on the scatter plot, we obtain the graph in Figure 4.44f.

- (d) We can use the regression formula stored in the calculator to approximate the fuel consumption in 1997 and 2002. According to the calculator (see Figure 4.44g), \( C(97) = 149.3 \). Note here that in the regression formula \( t \) represents years after 1900, and so 1997 would use the value \( t = 97 \). Similarly, fuel consumption in 2003 would be \( C(103) \approx 168.8 \) billion gallons.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_4.png)

The actual fuel consumption for 1997 was 150.4 billion gallons, very close to the predicted value. The actual value for 2003 was 170.0 billion gallons.

### Using a spreadsheet:

Note that 1970 is entered as 70 and the entry for 1970 is 92.3. The fuel data is given in billion gallons, so 92.3 represents 92,300,000,000 gallons.

![](img/dc317dd5d49b1e251f8b6236a66beb18_264_5.png)

- (a) Enter the data in Table 4.3 in the first two columns of the spreadsheet. The result should look something like Figure 4.44h.

- (b) Graphing the data in the first two columns of the spreadsheet produces the graph in Figure 4.44i. The graph is difficult to read, so the scale of the horizontal axis is changed so the minimum value is 65 and the vertical axis scale is changed so the minimum is 80. Finally, click on the “Fuel consumption” expression to the right of the graph and press the RETURN key. This removes the “Fuel consumption” expression from the graph, with a result looking something like Figure 4.44j.

- (c) We will use cubic regression. Right-click on one of the data points and select Add Trendline. Then select Polynomial and Order 3, as shown in

