
![](img/fc7b42e05f5134f23c6670046af93d32_585_0.png)

FIGURE 20.3 Fit of the saturation-growth-rate model to a yeast employed in the commercial production of beer.

![](img/fc7b42e05f5134f23c6670046af93d32_585_1.png)

FIGURE 20.4 Nonlinear regression to fit the saturation-growth-rate model to a yeast employed in the commercial production of beer.

generate a column of squared residuals that are summed, and the result is placed in cell D14. The Excel Solver is then invoked to minimize cell D14 by adjusting cells B1:B2. The result, as shown in Fig. 20.4, yields estimates of kmax = 1.23 and K = 22.14, with an Sr = 0.001302. Thus, although, as expected, the nonlinear regression yields a slightly better fit, the results are almost identical. In other applications, this may not be true (or the function

## 20.2 USE OF SPLINES TO ESTIMATE HEAT TRANSFER (CIVIL/ENVIRONMENTAL ENGINEERING)

Background. Lakes in the temperate zone can become thermally stratified during the summer. As depicted in Fig. 20.5, warm, buoyant water near the surface overlies colder, denser bottom water. Such stratification effectively divides the lake vertically into two layers: the epilimnion and the hypolimnion separated by a plane called the thermocline.

Thermal stratification has great significance for environmental engineers studying the pollution of such systems. In particular, the thermocline greatly diminishes mixing between the two layers. As a result, decomposition of organic matter can lead to severe depletion of oxygen in the isolated bottom waters.

The location of the thermocline can be defined as the inflection point of the temperature-depth curve—that is, the point at which d²T/dz² = 0. It is also the point at which the absolute value of the first derivative or gradient is a maximum. Use cubic splines to determine the thermocline depth for Platte Lake (Table 20.2). Also use the splines to determine the value of the gradient at the thermocline.

Solution. The data is analyzed with a program that was developed based on the pseudocode from Fig. 18.18. The results are displayed in Table 20.3, which lists the spline

![](img/fc7b42e05f5134f23c6670046af93d32_586_0.png)

FIGURE 20.5 Temperature versus depth during summer for Platte Lake, Michigan.

TABLE 20.2 Temperature versus depth during summer for Platte Lake, Michigan.

| T, °C | 22.8 | 22.8 | 22.8 | 20.6 | 13.9 | 11.7 | 11.1 | 11.1 |
|---|---|---|---|---|---|---|---|---|
| z, m | 0 | 2.3 | 4.9 | 9.1 | 13.7 | 18.3 | 22.9 | 27.2 |

predictions along with first and second derivatives at intervals of 1 m down through the water column.

The results are plotted in Fig. 20.6. Notice how the thermocline is clearly located at the depth where the gradient is highest (that is, the absolute value of the derivative is greatest) and the second derivative is zero. The depth is 11.33 m and the gradient at this point is –1.61°C/m.

| Depth (m) | T (C) | dT/dz | d2T/dz2 | Depth (m) | T (C) | dT/dz | d2T/dz2 |
|---|---|---|---|---|---|---|---|
| 0. | 22.8000 | -.0115 | .0000 | 15. | 12.7652 | -.6518 | .3004 |
| 1. | 22.7907 | -.0050 | .0130 | 16. | 12.2483 | -.3973 | .2086 |
| 2. | 22.7944 | .0146 | .0261 | 17. | 11.9400 | -.2346 | .1167 |
| 3. | 22.8203 | .0305 | -.0085 | 18. | 11.7484 | -.1638 | .0248 |
| 4. | 22.8374 | -.0055 | -.0635 | 19. | 11.5876 | -.1599 | .0045 |
| 5. | 22.7909 | -.0966 | -.1199 | 20. | 11.4316 | -.1502 | .0148 |
| 6. | 22.6229 | -.2508 | -.1884 | 21. | 11.2905 | -.1303 | .0251 |
| 7. | 22.2665 | -.4735 | -.2569 | 22. | 11.1745 | -.1001 | .0354 |
| 8. | 21.6531 | -.7646 | -.3254 | 23. | 11.0938 | -.0596 | .0436 |
| 9. | 20.7144 | -1.1242 | -.3939 | 24. | 11.0543 | -.0212 | .0332 |
| 10. | 19.4118 | -1.4524 | -.2402 | 25. | 11.0480 | .0069 | .0229 |
| 11. | 17.8691 | -1.6034 | -.0618 | 26. | 11.0646 | .0245 | .0125 |
| 12. | 16.2646 | -1.5759 | .1166 | 27. | 11.0936 | .0318 | .0021 |
| 13. | 14.7766 | -1.3702 | .2950 | 28. | 11.1000 | .0000 | .0000 |
| 14. | 13.5825 | -.9981 | .3923 | | | | |

FIGURE 20.6 Plots of [a] temperature, [b] gradient, and [c] second derivative versus depth [m] generated with the cubic spline program. The thermocline is located at the inflection point of the temperature-depth curve.

![](img/fc7b42e05f5134f23c6670046af93d32_587_0.png)

## 20.3 FOURIER ANALYSIS (ELECTRICAL ENGINEERING)

Background. Fourier analysis is used in many areas of engineering. However, it is extensively employed in electrical engineering applications such as signal processing.

In 1848, Johann Rudolph Wolf devised a method for quantifying solar activity by counting the number of individual spots and groups of spots on the sun's surface. He computed a quantity, now called a Wolf sunspot number, by adding 10 times the number of groups plus the total count of individual spots. As in Fig. 20.7, the record of this number extends back to 1700. On the basis of the early historical records, Wolf determined the cycle's length to be 11.1 years.

Use a Fourier analysis to confirm this result by applying an FFT to the data from Fig. 20.7. Pinpoint the period by developing a power versus period plot.

Solution. The data for year and sunspot number was downloaded from the Web1 and stored in a tab-delimited file: sunspot.dat. The file can be loaded into MATLAB software and the year and number information assigned to vectors of the same name,

```
>> load sunspot.dat
>> year=sunspot(:,1);number=sunspot(:,2);
```

Next, an FFT can be applied to the sunspot numbers

```
>> y=fft(number);
```

After getting rid of the first harmonic, the length of the FFT is determined (n) and then the power and frequency are calculated,

```
>> y(1)=[ ];
>> n=length(y);
>> power=abs(y(1:n/2)).^2;
>> nyquist=1/2;
>> freq=(1:n/2)/(n/2)*nyquist;
```

FIGURE 20.7 Plot of Wolf sunspot number versus year.

![](img/fc7b42e05f5134f23c6670046af93d32_588_0.png)

![](img/fc7b42e05f5134f23c6670046af93d32_589_0.png)

FIGURE 20.8 Power spectrum for Wolf sunspot numbers.

At this point, the power spectrum is a plot of power versus frequency. However, because period is more meaningful in the present context, we can determine the period and a power-period plot.

```
>> period=1./freq;
>> plot(period,power)
```

The result, as shown in Fig. 20.8, indicates a peak at about 11 years. The exact value can be computed with

```
>> index=find(power==max(power));
>> period(index)
```

ans =
10.9259

## 20.4 ANALYSIS OF EXPERIMENTAL DATA (MECHANICAL/AEROSPACE ENGINEERING)

Background. Engineering design variables are often dependent on several independent variables. Often this functional dependence is best characterized by multivariate power equations. As discussed in Sec. 17.3, a multiple linear regression of log-transformed data provides a means to evaluate such relationships.

For example, a mechanical engineering study indicates that fluid flow through a pipe is related to pipe diameter and slope (Table 20.4). Use multiple linear regression to analyze this data. Then use the resulting model to predict the flow for a pipe with a diameter of 2.5 ft and a slope of 0.025 ft/ft.

Solution. The power equation to be evaluated is

$Q = a_0 D^{a_1} S^{a_2}$

| Experiment | Diameter, ft | Slope, ft/ft | Flow, ft³/s |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 0.001 | 1.4 |
| 2 | 2 | 0.001 | 8.3 |
| 3 | 3 | 0.001 | 24.2 |
| 4 | 1 | 0.01 | 4.7 |
| 5 | 2 | 0.01 | 28.9 |
| 6 | 3 | 0.01 | 84.0 |
| 7 | 1 | 0.05 | 11.1 |
| 8 | 2 | 0.05 | 69.0 |
| 9 | 3 | 0.05 | 200.0 |

where Q = flow (ft³/s), S = slope (ft/ft), D = pipe diameter (ft), and a₀, a₁, and a₂ = coefficients. Taking the logarithm of this equation yields

```
log Q = log a₀ + a₁ log D + a₂ log S
```

In this form, the equation is suited for multiple linear regression because log Q is a linear function of log S and log D. Using the logarithm (base 10) of the data in Table 20.4, we can generate the following normal equations expressed in matrix form [recall Eq. (17.22)]:

```
[ 9    2.334   -18.903 ] [ log a₀ ]   = [ 11.691 ]
[ 2.334  0.954   -4.903  ] { a₁   }   = { 3.945   }
[ -18.903 -4.903  44.079 ] { a₂   }   { -22.207 }
```

This system can be solved using Gauss elimination for

```
log a₀ = 1.7475

a₁ = 2.62

a₂ = 0.54
```

Since log a₀ = 1.7475, then a₀ = 10¹·⁷⁴⁷⁵ = 55.9 and Eq. (20.6) is

```
Q = 55.9 D²·⁶² S⁰·⁵⁴ (20.7)
```

Eq. (20.7) can be used to predict flow for the case of D = 2.5 ft and S = 0.025 ft/ft, as in

```
Q = 55.9(2.5)²·⁶²(0.025)⁰·⁵⁴ = 84.1 ft³/s
```

It should be noted that Eq. (20.7) can be used for other purposes besides computing flow. For example, the slope is related to head loss h_L and pipe length L by S = h_L/L. If this relationship is substituted into Eq. (20.7) and the resulting formula solved for h_L, the following equation can be developed:

```
h_L = L / 1721 Q¹·⁸⁵ D⁴·⁸⁵
```

This relationship is called the Hazen-Williams equation.
