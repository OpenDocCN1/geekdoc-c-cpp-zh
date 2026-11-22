20.14 Determine an equation to predict metabolism rate as a function of mass based on the following data:

| Animal | Mass, kg | Metabolism, watts |
| :--- | :--- | :--- |
| Cow | 400 | 270 |
| Human | 70 | 82 |
| Sheep | 45 | 50 |
| Hen | 2 | 4.8 |
| Rat | 0.3 | 1.45 |
| Dove | 0.16 | 0.97 |

20.15 Human blood behaves as a Newtonian fluid (see Prob. 20.55) in the high shear rate region where \(\dot{\gamma} > 100\). In the low shear rate region where \(\dot{\gamma} < 50\), the red cells tend to aggregate into what are called rouleaux, which make the fluid behavior depart from Newtonian. This low shear rate region is called the Casson region, and there is a transition region between the two distinct flow regions. In the Casson region as shear rate approaches zero, the shear stress goes to a finite value, similar to a Bingham plastic,

| \(\sigma, 10^3 \text{ N/m}^2\) | 87.8 | 96.6 | 176 | 263 | 351 | 571 | 834 | 1229 | 1624 | 2107 | 2678 | 3380 | 4258 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \(\dot{\epsilon}, 10^{-3} \text{ m/m}\) | 153 | 204 | 255 | 306 | 357 | 408 | 459 | 510 | 561 | 612 | 663 | 714 | 765 |

which is called the yield stress, \(\tau_y\), and this stress must be overcome in order to initiate flow in stagnate blood. Flow in the Casson region is usually plotted as the square root of shear rate versus the square root of shear stress, and follows a straight line relationship when plotted in this way. The Casson relationship is

\(\sqrt{\tau} = \sqrt{\tau_y} + K_c \sqrt{\dot{\gamma}}\)

where \(K_c\) = consistency index. In the table below are experimentally measured values of \(\dot{\gamma}\) and \(\tau\) from a single blood sample over the Casson and Newtonian flow regions.

| \(\dot{\gamma}, 1/\text{s}\) | 0.91 | 3.3 | 4.1 | 6.3 | 9.6 | 23 | 36 | 49 | 65 | 105 | 126 | 215 | 315 | 402 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \(\tau, \text{N/m}^2\) | 0.059 | 0.15 | 0.19 | 0.27 | 0.39 | 0.87 | 1.33 | 1.65 | 2.11 | 3.44 | 4.12 | 7.02 | 10.21 | 13.01 |
| Region | Casson | | | | | | | Transition | | | | Newtonian | | |

Find the values of \(K_c\) and \(\tau_y\) using linear regression in the Casson region, and find \(\mu\) by using linear regression in the Newtonian region. Also find the correlation coefficient for each regression analysis. Plot the two regression lines on a Casson plot (\(\sqrt{\tau}\) versus \(\sqrt{\dot{\gamma}}\)) and extend the regression lines as dashed lines into adjoining regions; also include the data points in the plot. Limit the shear rate region to \(0 < \sqrt{\dot{\gamma}} < 15\).

20.16 Soft tissue follows an exponential deformation behavior in uniaxial tension while it is in the physiologic or normal range of elongation. This can be expressed as

\(\sigma = \frac{E_0}{a} (e^{a\epsilon} - 1)\)

where \(\sigma\) = stress, \(\epsilon\) = strain, and \(E_0\) and \(a\) are material constants that are determined experimentally. To evaluate the two material constants, the above equation is differentiated with respect to \(\epsilon\). Using the above equation establishes the fundamental relationship for soft tissue

\(\frac{d\sigma}{d\epsilon} = E_0 + a\sigma\)

To evaluate \(E_a\) and \(a\), stress-strain data is plotted as \(d\sigma/d\epsilon\) versus \(\sigma\) and the intercept and slope of this plot are the two material constants, respectively.

In the following table is stress-strain data for heart chordae tendineae (small tendons used to hold heart valves closed during contraction of the heart muscle; this data is from loading the tissue, while different curves were produced on unloading).

Calculate the derivative \(d\sigma/d\epsilon\) using finite differences. Plot the data and eliminate the data points near the zero points that appear not to follow the straight-line relationship. The error in this data comes from the inability of the instrumentation to read the small values in this region. Perform a regression analysis of the remaining data points to determine the values of \(E_a\) and \(a\).

Plot the stress versus strain data points along with the analytic curve expressed by the first equation. This will indicate how well the analytic curve matches the data.

Many times this does not work well because the value of \(E_a\) is difficult to evaluate using this technique. To solve this problem \(E_a\) is

is not used. A data point is selected (\(\bar{\sigma}, \bar{\epsilon}\)) that is in the middle of the regression analysis range. These values are substituted into the first equation and a value for \(E_0/a\) is determined and substituted into the first equation, which becomes

\(\sigma = \left( \frac{\bar{\sigma}}{e^{a\bar{\epsilon}} - 1} \right) (e^{a\epsilon} - 1)\)