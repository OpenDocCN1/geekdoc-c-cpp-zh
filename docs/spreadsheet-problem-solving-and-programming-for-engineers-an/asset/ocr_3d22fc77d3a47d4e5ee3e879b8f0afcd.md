![](bbox=[0.15, 0.09, 0.85, 0.35])

FIGURE 7.4 Bracketing method with midpoint selected.

Each time the bisection method is repeated, the interval containing the solution is cut in half. After n repetitions, in terms of the original bracket, the interval will be

$$rac{x_H - x_L}{2^n}$$ (7.3)

For 10 iterations, this will be about 1/1,000 of the original interval, and, after 20 iterations, about 1 part in a million.3 And the solution is guaranteed to be in that final interval. For almost all practical scenarios, the latter precision is more than adequate.

Now, we will return to Example 7.1 to illustrate how to implement this method on the spreadsheet.

![](bbox=[0.15, 0.64, 0.85, 0.85])

FIGURE 7.5 Bisection method with second iteration shown.