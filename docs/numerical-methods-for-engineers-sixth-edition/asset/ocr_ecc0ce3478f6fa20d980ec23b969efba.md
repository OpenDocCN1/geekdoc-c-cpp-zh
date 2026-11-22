17.26 The data below represents the bacterial growth in a liquid culture over a number of days.

| Day | 0 | 4 | 8 | 12 | 16 | 20 |
|---|---|---|---|---|---|---|
| Amount x 10^6 | 67 | 84 | 98 | 125 | 149 | 185 |

A best-fit equation to the data trend. Try several possibilities—linear, parabolic, and exponential. Use the software package of your choice to find the best equation to predict the amount of bacteria after 40 days.

17.27 The concentration of E. coli bacteria in a swimming area is monitored after a storm:

| t [hr] | 4 | 8 | 12 | 16 | 20 | 24 |
|---|---|---|---|---|---|---|
| c [CFU/100 mL] | 1590 | 1320 | 1000 | 900 | 650 | 560 |

The time is measured in hours following the end of the storm and the unit CFU is a "colony forming unit". Use this data to estimate (a) the concentration at the end of the storm (t = 0) and (b) the time at which the concentration will reach 200 CFU/100 mL. Note that your choice of model should be consistent with the fact that negative concentrations are impossible and that the bacteria concentration always decreases with time.

17.28 An object is suspended in a wind tunnel and the force measured for various levels of wind velocity. The results are tabulated below.

| v, m/s | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 |
|---|---|---|---|---|---|---|---|---|
| F, N | 25 | 70 | 380 | 550 | 610 | 1220 | 830 | 1450 |

Use least-squares regression to fit this data with (a) a straight line, (b) a power equation based on log transformations, and (c) a power model based on nonlinear regression. Display the results graphically.

17.29 Fit a power model to the data from Prob. 17.28, but use natural logarithms to perform the transformations.

17.30 Derive the least-squares fit of the following model:

$y = a_1 x + a_2 x^2 + e$

That is, determine the coefficients that results in the least-squares fit for a second-order polynomial with a zero intercept. Test the approach by using it to fit the data from Prob. 17.28.

17.31 In Prob. 17.11 we used transformations to linearize and fit the following model:

$y = a_4 x^{b_4 e^x}$

Use nonlinear regression to estimate a4 and b4 based on the following data. Develop a plot of your fit along with the data.

| x | 0.1 | 0.2 | 0.4 | 0.6 | 0.9 | 1.3 | 1.5 | 1.7 | 1.8 |
|---|---|---|---|---|---|---|---|---|---|
| y | 0.75 | 1.25 | 1.45 | 1.25 | 0.85 | 0.55 | 0.35 | 0.28 | 0.18 |