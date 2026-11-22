# PROBLEMS

# Chemical/Bio Engineering

20.1 Perform the same computation as in Sec. 20.1, but use linear regression and transformations to fit the data with a power equation. Assess the result.

20.2 You perform experiments and determine the following values of heat capacity c at various temperatures T for a gas:

| T, °C | -50 | -30 | 0 | 60 | 90 | 110 |
|---|---|---|---|---|---|---|
| c | 1270 | 1280 | 1350 | 1480 | 1580 | 1700 |

Use regression to determine a model to predict c as a function of T.

20.3 It is known that the tensile strength of a plastic increases as a function of the time it is heat-treated. The following data are collected:

| Time | 10 | 15 | 20 | 25 | 40 | 50 | 55 | 60 | 75 |
|---|---|---|---|---|---|---|---|---|---|
| Tensile strength | 5 | 20 | 18 | 40 | 33 | 54 | 70 | 60 | 78 |

(a) Fit a straight line to this data and use the equation to determine the tensile strength at a time of 32 min.
(b) Repeat the analysis but for a straight line with a zero intercept.

20.4 The following data were gathered to determine the relationship between pressure and temperature of a fixed volume of 1 kg of nitrogen. The volume is 10 m³.

| T, °C | -40 | 0 | 40 | 80 | 120 | 160 |
|---|---|---|---|---|---|---|
| p, N/m² | 6900 | 8100 | 9300 | 10,500 | 11,700 | 12,900 |

Employ the ideal gas law pV = nRT to determine R on the basis of this data. Note that for the law, T must be expressed in kelvins.

20.5 The specific volume of a superheated steam is listed in steam tables for various temperatures. For example, at a pressure of 3000 kN/m², absolute:

| T, °F | 700 | 720 | 740 | 760 | 780 |
|---|---|---|---|---|---|
| v, ft³/lbm | 0.0977 | 0.12184 | 0.14060 | 0.15509 | 0.16649 |

Determine v at T = 750°F.

20.6 A reactor is thermally stratified as in the following table:

| Depth, m | 0 | 0.5 | 1.0 | 1.5 | 2.0 | 2.5 | 3.0 |
|---|---|---|---|---|---|---|---|
| Temperature, °C | 70 | 68 | 55 | 22 | 13 | 11 | 10 |

As depicted in Fig. P20.6, the tank can be idealized as two zones separated by a strong temperature gradient or thermocline. The depth of this gradient can be defined as the inflection point of the temperature-depth curve—that is, the point at which d²T/dz² = 0.

![](bbox=[0.56, 0.12, 0.92, 0.38])

Figure P20.6

At this depth, the heat flux from the surface to the bottom layer can be computed with Fourier's law,
J = -k dT/dz

Use a cubic spline fit of this data to determine the thermocline depth. If k = 0.02 cal/(s · cm · °C) compute the flux across this interface.

20.7 In Alzheimer's disease, the number of neurons in the cortex decreases as the disease progresses. The following data was taken to determine the number of neurotransmitter receptors left in a diseased brain. Free neurotransmitter ([F]) was incubated with tissue and the concentration that bound specifically to a receptor ([B]) was measured. When binding is specific to a receptor, the concentration bound is related to the free concentration by the following relationship:

[B] = B_max[F] / (K + [F])

Using the data below, determine the parameters that minimize the sum of the squares of the residuals. Also, compute r².

| [f], mM | 0.1 | 0.5 | 1 | 5 | 10 | 20 | 50 |
|---|---|---|---|---|---|---|---|
| [B], mM | 10.57 | 36.61 | 52.93 | 82.65 | 89.46 | 94.35 | 101.00 |

20.8 The following data were taken from a stirred tank reactor for the reaction A -> B. Use the data to determine the best possible estimates for k01 and E1 for the following Kinetic model,
-dA/dt = k01 e^(-E1/RT) A
where R is the gas constant and equals 0.00198 Kcal/mol/K