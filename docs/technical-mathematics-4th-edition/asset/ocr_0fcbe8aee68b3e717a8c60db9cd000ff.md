| Time (s) | 0 | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 |
|---|---|---|---|---|---|---|---|---|---|---|
| Temperature (°F) | 180 | 164 | 153 | 141 | 130 | 121 | 116 | 111 | 106 | 102 |

# ## SOLUTION

# ### Using a Calculator

Enter the data into the L1 and L2 lists as before. A graph of these 10 points is in Figure 12.5a. The calculator produces the exponential regression y ≈ 172.9678(0.9937)^x. When this regression equation is graphed with the original data, we get the result shown in Figure 12.5b.

![](bbox=[0.1, 0.24, 0.3, 0.35])

While this does not look “too” bad, we can see that it is not realistic when we look at the same information for 180 s (3 min), as shown in Figure 12.5c. The graph of y = 72 has been added to the graph. Remember, the room was 72°F; so we would not expect the coffee to get cooler than 72°F. In fact, according to this regression formula, after 3 min the coffee has cooled about 55.4°. This does not make sense and would seem to indicate that this is not a very good regression function.

![](bbox=[0.1, 0.43, 0.3, 0.54])

What happened and how can we correct this? The exponential function produced by the calculator has a horizontal asymptote at the x-axis. If we want to use exponential regression with this data we will have to adjust the y-values so that they approach 0. In this case, we know that the coffee will never get below 72°F, so we will subtract 72 from each y-value and perform the exponential regression on the adjusted values.

```
Begin by saving the values in L2. Go the home screen, and press [2nd] [2] [L3] [ENTER]. You should see
{180 164 153 141 ...
```

on the screen. This copies all the values in L2 into L3. To subtract 72 from each of the values in L2, press [2nd] [2] [L2] [ENTER]. You should now see
{108 92 81 69 58 ...

![](bbox=[0.1, 0.61, 0.3, 0.72])

on the screen. Now, compute the exponential regression by pressing [STAT] [right arrow] 0 [0:ExpReg] [ENTER]. The result is
y ≈ 105.7977(0.9858)^x

This is not the final answer. Remember, this regression was performed on y-values that were 72 less than the values in Table 12.2. To get the regression equation we will add 72 to this equation and obtain the function:
T(t) = 105.7977(0.9858)^t + 72

![](bbox=[0.1, 0.78, 0.3, 0.9])

When the function T is graphed with the original data (in L1 and L3) and the line y = 72, we get the graph in Figure 12.5d. Notice that this regression curve does not cross the line y = 72.