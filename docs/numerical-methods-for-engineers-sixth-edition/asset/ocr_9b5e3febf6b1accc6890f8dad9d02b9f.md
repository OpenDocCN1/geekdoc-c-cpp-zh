Using this approach, experimental data that is well defined will produce a good match of the data points and the analytic curve. Use this new relationship and again plot the stress versus strain data points and this new analytic curve.

20.17 The thickness of the retina changes during certain eye diseases. One way to measure retinal thickness is to shine a low-energy laser at the retina and record the reflections on film. Because of the optical properties of the eye, the reflections from the front surface of the retina and the back surface of the retina will appear as two lines on the film separated by a distance. The distance between two lines on the film is proportional to the thickness of the retina. Below is data taken from the scanned film. Fit two Gaussian-shaped curves of arbitrary height and location to the data and determine the distance between the centers of the two peaks. A Gaussian has the form

\( f(x) = \frac{k e^{-4(x-a)^2}}{\sqrt{\pi}} \)

where k and a are constants that relate to the peak height and the center of the peak, respectively.

| Position | Light Intensity | Position | Light Intensity |
|---|---|---|---|
| 0.17 | 5.10 | 0.31 | 25.31 |
| 0.18 | 5.10 | 0.32 | 23.79 |
| 0.19 | 5.20 | 0.33 | 19.10 |
| 0.20 | 5.87 | 0.34 | 12.45 |
| 0.21 | 8.72 | 0.35 | 8.22 |
| 0.22 | 16.04 | 0.36 | 6.12 |
| 0.23 | 26.35 | 0.37 | 5.35 |
| 0.24 | 31.63 | 0.38 | 5.15 |
| 0.25 | 26.51 | 0.39 | 5.10 |
| 0.26 | 16.68 | 0.40 | 5.09 |
| 0.27 | 10.80 | 0.41 | 5.09 |
| 0.28 | 11.26 | 0.42 | 5.09 |
| 0.29 | 16.03 | 0.43 | 5.09 |
| 0.3 | 21.96 | 0.44 | 5.09 |

20.18 The data tabulated below was generated from an experiment initially containing pure ammonium cyanate (NH4OCN). It is known that such concentration changes can be modeled by the following equation:

\( c = \frac{c_0}{1 + k c_0 t} \)

where c0 and k are parameters. Use a transformation to linearize this equation. Then use linear regression to predict the concentration at t = 160 min.

| t [min] | c [mol/L] |
|---|---|
| 0 | 0.381 |
| 20 | 0.264 |
| 50 | 0.180 |
| 65 | 0.151 |
| 150 | 0.086 |

# Civil/Environmental Engineering

20.19 The shear stresses, in kilopascals (kPa), of nine specimens taken at various depths in a clay stratum are listed below. Estimate the shear stress at a depth of 4.5 m.

| Depth, m | 1.9 | 3.1 | 4.2 | 4.3 | 5.1 | 5.8 | 6.9 | 8.1 | 9.3 | 10.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| Stress, kPa | 14.4 | 28.7 | 19.2 | 43.1 | 33.5 | 52.7 | 71.8 | 62.2 | 76.6 | |

20.20 A transportation engineering study was conducted to determine the proper design of bike lanes. Data were gathered on bike-lane widths and average distance between bikes and passing cars. The data from nine streets are

| Distance, m | 2.4 | 1.5 | 2.4 | 1.8 | 1.8 | 2.9 | 1.2 | 3 | 1.2 |
|---|---|---|---|---|---|---|---|---|---|
| Lane width, m | 2.9 | 2.1 | 2.3 | 2.1 | 1.8 | 2.7 | 1.5 | 2.9 | 1.5 |

(a) Plot the data.
(b) Fit a straight line to the data with linear regression. Add this line to the plot.
(c) If the minimum safe distance between bikes and passing cars is considered to be 2 m, determine the corresponding minimum lane width.

20.21 The saturation concentration of dissolved oxygen in water as a function of temperature and chloride concentration is listed in Table P20.21. Use interpolation to estimate the dissolved oxygen level for T = 18°C with chloride = 10 g/L.

20.22 For the data in Table P20.21, use polynomial regression to derive a third-order predictive equation for dissolved oxygen concentration as a function of temperature for the case where chloride concentration is equal to 10 g/L. Use the equation to estimate the dissolved oxygen concentration for T = 8°C.

20.23 Use nonlinear regression to derive a predictive equation for dissolved oxygen concentration as a function of temperature and chloride based on the data from Table P20.21. Use the equation to estimate the concentration of dissolved oxygen for a chloride concentration of 5 g/L at T = 17°C.

20.24 As compared to the models from Probs. 22.22 and 20.23, a somewhat more sophisticated model that accounts for the effect of both temperature and chloride on dissolved oxygen saturation can be hypothesized as being of the form,

\( o_s = a_0 + f_2(T) + f_1(c) \)

That is, a constant plus a third-order polynomial in temperature and a linear relationship in chloride are assumed to yield superior results. Use the general linear least-squares approach to fit this model to the data in Table P20.21. Use the resulting equation to estimate the dissolved oxygen concentration for a chloride concentration of 10 g/L at T = 20°C.