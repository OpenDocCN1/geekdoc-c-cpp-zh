![](bbox=[0.25, 0.08, 0.8, 0.36])

![](bbox=[0.25, 0.39, 0.8, 0.66])

Notice that the numerator and the denominator functions diverge to enormous values from 10^23 to 10^24 at longer times. We also notice that denominator gets larger than the numerator faster at times over 5000. In that larger time range the division gives reasonable numbers. At shorter times, this plot shows a region where the value of the denominator is quite small and the numerator is diverging to very large values. But, plot range is so large that it makes seeing the instabilities at the shorter times difficult.

Instead of plotting, we can compute the values for the numerator, denominator, and their ratio between zero and 5000 in steps of 250. Remember the concentration of A coming into the system within the calculation is 1 mole per liter and should always be a fraction between zero