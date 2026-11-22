interpolation. Base it on the pseudocode from Fig. 18.11. Test it by duplicating Example 18.7.

18.22 A useful application of Lagrange interpolation is called table look-up. As the name implies, this involves “looking-up” an intermediate value from a table. To develop such an algorithm, the table of x and f(x) values are first stored in a pair of one-dimensional arrays. These values are then passed to a function along with the x value you wish to evaluate. The function then performs two tasks. First, it loops down through the table until it finds the interval within which the unknown lies. Then it applies a technique like Lagrange interpolation to determine the proper f(x) value. Develop such a function using a cubic Lagrange polynomial to perform the interpolation. For intermediate intervals, this is a nice choice because the unknown will be located in the interval in the middle of the four points necessary to generate the cubic. For the first and last intervals, use a quadratic Lagrange polynomial, and have your code detect when the user requests a value outside the range of x’s. For such cases, the function should display an error message. Test your program for f(x) = ln x using data from x = 1, 2, ..., 10.

18.23 Develop, debug, and test a program in either a high-level language or macro language of your choice to implement cubic spline interpolation based on Fig. 18.18. Test the program by duplicating Example 18.10.

18.24 Use the software developed in Prob. 18.23 to fit cubic splines through the data in Probs. 18.5 and 18.6. For both cases, predict f(2.25).

18.25 Use the portion of the given steam table for superheated H2O at 200 MPa (a) to find the corresponding entropy s for a specific volume v of 0.108 m3/kg with linear interpolation, (b) find the same corresponding entropy using quadratic interpolation, and (c) find the volume corresponding to an entropy of 6.6 using inverse interpolation.

| v [m³/kg] | 0.10377 | 0.11144 | 0.1254 |
|---|---|---|---|
| s [kJ/kg·K] | 6.4147 | 6.5453 | 6.7664 |

18.26 Runge’s function is written as

f(x) = \frac{1}{1 + 25x^2}

(a) Develop a plot of this function for the interval from x = -1 to 1.

(b) Generate and plot the fourth-order Lagrange interpolating polynomial using equispaced function values corresponding to x = -1, -0.5, 0, 0.5, and 1.

(c) Use the five points from (b) to estimate f(0.8) with first- through fourth-order Newton interpolating polynomials.

(d) Generate and plot a cubic spline using the five points from (b).

(e) Discuss your results.

18.27 The following is the built-in humps function that MATLAB uses to demonstrate some of its numerical capabilities:

f(x) = \frac{1}{(x - 0.3)^2 + 0.01} + \frac{1}{(x - 0.9)^2 + 0.04} - 6

The humps function exhibits both flat and steep regions over a relatively short x range. Generate values of this function at intervals of 0.1 over the range from x = 0 to 1. Fit this data with a cubic spline and create a plot comparing the fit with the exact humps function.

18.28 The following data defines the sea-level concentration of dissolved oxygen for fresh water as a function of temperature:

| T °C | 0 | 8 | 16 | 24 | 32 | 40 |
|---|---|---|---|---|---|---|
| o, mg/L | 14.621 | 11.843 | 9.870 | 8.418 | 7.305 | 6.413 |

Estimate o(27) using (a) linear interpolation, (b) Newton’s interpolating polynomial, and (c) cubic splines. Note that the exact result is 7.986 mg/L.

18.29 Generate eight equally-spaced points from the function f(t) = sin²t

from t = 0 to 2π. Fit this data with (a) a seventh-order interpolating polynomial and (b) a cubic spline.

18.30 Temperatures are measured at various points on a heated plate (Table P18.30). Estimate the temperature at (a) x = 4, y = 3.2, and (b) x = 4.3, y = 2.7.

# TABLE P18.30 Temperature [°C] at various points on a square heated plate.

| | x = 0 | x = 2 | x = 4 | x = 6 | x = 8 |
|---|---|---|---|---|---|
| y = 0 | 100.00 | 90.00 | 80.00 | 70.00 | 60.00 |
| y = 2 | 85.00 | 64.49 | 53.50 | 48.15 | 50.00 |
| y = 4 | 70.00 | 48.90 | 38.43 | 35.03 | 40.00 |
| y = 6 | 55.00 | 38.78 | 30.39 | 27.07 | 30.00 |
| y = 8 | 40.00 | 35.00 | 30.00 | 25.00 | 20.00 |