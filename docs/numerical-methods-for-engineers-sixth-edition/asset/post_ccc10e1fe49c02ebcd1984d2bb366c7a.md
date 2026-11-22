
| Function | Description |
|---|---|
| polyfit | Fit polynomial to data |
| interp1 | 1-D interpolation (1-D table lookup) |
| interp2 | 2-D interpolation (2-D table lookup) |
| spline | Cubic spline data interpolation |
| fft | Discrete Fourier transform |

## EXAMPLE 19.5 Using MATLAB for Curve Fitting

Problem Statement. Explore how MATLAB can be employed to fit curves to data. To do this, use the sine function to generate equally spaced f(x) values from 0 to 10. Employ a step size of 1 so that the resulting characterization of the sine wave is sparse (Fig. 19.22). Then, fit it with (a) linear interpolation, (b) a fifth-order polynomial, and (c) a cubic spline.

## Solution.

(a) The values for the independent and the dependent variables can be entered into vectors by

```
>> x=0:10;
>> y=sin(x);
```

A new, more finely spaced vector of independent variable values can be generated and stored in the vector xi,

```
>> xi=0:.25:10;
```

The MATLAB function interp1 can then be used to generate dependent variable values yi for all the xi values using linear interpolation. Both the original data (x, y) along with the linearly interpolated values can be plotted together, as shown in the graph below:

```
>> yi=interp1(x,y,xi);
>> plot(x,y,'o',xi,yi)
```

![](img/fc7b42e05f5134f23c6670046af93d32_576_0.png)

(b) Next, the MATLAB polyfit function can be used to generate the coefficients of a fifth-order polynomial fit of the original sparse data,

```
>> p=polyfit(x,y,5)
```

```
p= 0.0008 -0.0290 0.3542 -1.6854 2.5860 -0.0915
```

where the vector p holds the polynomial's coefficients. These can, in turn, be used to generate a new set of yi values, which can again be plotted along with the original sparse sample,

```
>> yi = polyval(p,xi);
>> plot(x,y,'o',xi,yi)
```

![](img/fc7b42e05f5134f23c6670046af93d32_576_1.png)

Thus, the polynomial captures the general pattern of the data, but misses most of the points.

(c) Finally, the MATLAB spline function can be used to fit a cubic spline to the original sparse data in the form of a new set of yi values, which can again be plotted along with the original sparse sample,

```
>> yi=spline(x,y,xi);
>> plot(x,y,'o',xi,yi)
```

![](img/fc7b42e05f5134f23c6670046af93d32_577_0.png)

It should be noted that MATLAB also has excellent capabilities to perform Fourier analysis. We devote Sec. 20.3 to an example of how this can be done.

MATLAB has two built-in functions for two- and three-dimensional piecewise interpolation: `interp2` and `interp3`. As you might expect from their names, these functions operate in a similar fashion to `interp1`. For example, a simple representation of the syntax of `interp2` is

```
zi = interp2(x, y, z, xi, yi, 'method')
```

where x and y = matrices containing the coordinates of the points at which the values in the matrix z are given, zi = a matrix containing the results of the interpolation as evaluated at the points in the matrices xi and yi, and method = the desired method. Note that the methods are identical to those used by interp1; that is, linear, nearest, spline, and cubic.

As with interp1, if the method argument is omitted, the default is linear interpolation. For example, interp2 can be used to make the same evaluation as in Example 18.11 as

```
>> x=[2 9];
>> y=[1 6];
>> z=[60 57.5;55 70];
>> interp2(x,y,z,5.25,4.8)
```

```
ans =
61.2143
```

## 19.8.3 Mathcad

Mathcad can perform a wide variety of statistical, curve-fitting, and data-smoothing tasks. These include relatively simple jobs like plotting histograms and calculating population statistic summaries such as mean, median, variance, standard deviations, and correlation coefficients. In addition, Mathcad contains a number of functions for performing regression. The slope and intercept functions return the slope and intercept of the least-squares regression fit line. The regress function is used for nth-order polynomial regression of a complete data set. The loess function performs localized nth-order polynomial regression over spans of the data that you can specify. The interp function can be used to return intermediate values of y from a regression fit for a given x point. The regress and loess functions can also perform multivariate polynomial regression. Mathcad also provides the linfit function that is used to model data with a linear combination of arbitrary functions. Finally, the genfit function is available for cases where model coefficients appear in arbitrary form. In this case, the more difficult nonlinear equations must be solved by iteration.

Mathcad also has considerable capabilities for interpolation. It can predict intermediate values by connecting known data points with either straight lines (linear interpolation) using the linterp function or with cubic spline interpolation using cspline, pspline, or lspline. These spline functions allow you to try different ways to deal with interpolation at the end points of the data. The lspline function generates a spline curve that is a straight line at the end points. The pspline function generates a spline curve that is a parabola at the end points. The cspline function generates a spline curve that is cubic at the end points. The interp function uses the curve-fitting results and returns an interpolated y value given an x value. In addition, you can perform two-dimensional cubic spline interpolation by passing a surface through a grid of points.

Let's do an example that shows how Mathcad is used to perform spline interpolation (Fig. 19.23). The data we will fit is simply some evenly spaced points sampled from a sinusoid. After generating this data, the definition symbol and the lspline function are used to compute the spline coefficients. Then, an interpolation function, fit, is developed with the **interp** function in order to generate interpolated values for specific values of x. Mathcad designed this sequence of operations so that the interpolating polynomials would not have to be recalculated every time an interpolation is desired. With the functions in place, you can then interpolate at any location using fit(x), as shown with x = 2.5. You can also construct a plot of the data along with the interpolated spline as shown in Fig. 19.23.

### FIGURE 19.23 Cubic spline interpolation with Mathcad.

![](img/fc7b42e05f5134f23c6670046af93d32_578_0.png)

As another example of demonstrating some of Mathcad’s curve fitting capabilities let’s use the **fft** function for Fourier analysis as in Fig. 19.24. The first line uses the definition symbol to create i as a range variable. Next, x<sub>i</sub> is formulated using the **rnd** Mathcad function to impart a random component to a sinusoidal signal. The graph of the signal can be placed on the worksheet by clicking to the desired location. This places a red crosshair at that location. Then use the Insert/Graph/X-Y Plot pull-down menu to place an empty plot on the worksheet with placeholders for the expressions to be graphed and for the ranges of the x and y axes. Simply type x<sub>i</sub> in the placeholder on the y axis and i for the x-axis range. Mathcad does the rest to produce the first graph shown in Fig. 19.24. Once the graph has been created you can use the Format/Graph/X-Y Plot pull-down menu to vary the type of graph; change the color, type, and weight of the trace of the function; and add titles, labels, and other features. Next, c is defined as fft(x). This function returns the Fourier transform of x. The result is a vector c of complex coefficients that represent values in the frequency domain. A plot of the magnitude of c<sub>j</sub> is then constructed as described above.

### FIGURE 19.24 FFT with Mathcad.

![](img/fc7b42e05f5134f23c6670046af93d32_579_0.png)

## PROBLEMS

### 19.1
The average values of a function can be determined by
f(x) = (1/x) ∫₀ˣ f(x)dx. Use this relationship to verify the results of Eq. (19.13).

The solar radiation for Tucson, Arizona, has been tabulated as

| Time, mo | J | F | M | A | M | J | J | A | S | O | N | D |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Radiation, W/m² | 144 | 188 | 245 | 311 | 351 | 359 | 308 | 287 | 260 | 211 | 159 | 131 |

Assuming each month is 30 days long, fit a sinusoid to this data. Use the resulting equation to predict the radiation in mid-August, 19.9. The pH in a reactor varies sinusoidally over the course of a day. Use least-squares regression to fit Eq. (19.11) to the following data. Use your fit to determine the mean, amplitude, and time of maximum pH. Note that the period is 24 hr.

| Time, hr | 0 | 2 | 4 | 5 | 7 | 8.5 | 12 | 15 | 20 | 22 | 24 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| pH | 7.3 | 7.1 | 6.5 | 7.4 | 7.2 | 7.2 | 8.9 | 8.8 | 8.9 | 7.9 | 7 |

![](img/fc7b42e05f5134f23c6670046af93d32_580_0.png)
![](img/fc7b42e05f5134f23c6670046af93d32_580_1.png)

### 19.4
Use a continuous Fourier series to approximate the sawtooth wave in Fig. P19.4. Plot the first three terms along with the summation.

### 19.5
Use a continuous Fourier series to approximate the wave form in Fig. P19.5. Plot the first three terms along with the summation.

### 19.6
Construct amplitude and phase line spectra for Prob. 19.4.

### 19.7
Construct amplitude and phase line spectra for Prob. 19.5.

### 19.8
A half-wave rectifier can be characterized by
C₁ = [ 1/π + 1/2 sin t - 2/3π cos 2t - 2/15π cos 4t - 2/35π cos 6t - ... ]

where C₁ is the amplitude of the wave. Plot the first four terms along with the summation.

### 19.9
Construct amplitude and phase line spectra for Prob. 19.8. Develop a user-friendly program for the DFT based on the algorithm from Fig. 19.12. Test it by duplicating Fig. 19.13.

### 19.10
Develop a user-friendly program for the DFT based on the algorithm from Fig. 19.12. Test it by duplicating Fig. 19.13.

### 19.11
Use the program from Prob. 19.10 to compute a DFT for the triangular wave from Prob. 19.8. Sample the wave from t = 0 to 4T. Use 32, 64, and 128 sample points. Time each run and plot execution time versus N to verify Fig. 19.14.

### 19.12
Develop a user-friendly program for the FFT based on the algorithm from Fig. 19.12. Test it by duplicating Fig. 19.13.

### 19.13
Repeat Prob. 19.11 using the software you developed in Prob. 19.12.

### 19.14
An object is suspended in a wind tunnel and the force measured for various levels of wind velocity. The results are tabulated below. Use Excel's Trendline command to fit a power equation to this data. Plot V versus v along with the power equation and r².

| v, m/s | 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 |
|---|---|---|---|---|---|---|---|---|
| F, N | 25 | 70 | 380 | 550 | 610 | 1220 | 830 | 1450 |

### 19.15
Use the Excel Data Analysis ToolPak to develop a regression polynomial to the following data for the dissolved oxygen concentration of fresh water versus temperature at sea level. Determine the order of polynomial necessary to match the precision of the data.

| T, °C | 0 | 8 | 16 | 24 | 32 | 40 |
|---|---|---|---|---|---|---|
| o, mg/L | 14.62 | 11.84 | 9.87 | 8.42 | 7.31 | 6.41 |
