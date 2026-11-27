Given values for V and m_g, and the other constant parameter values, we want to be able to solve for P and T. We can approach this problem as the solution of two nonlinear algebraic equations; however, we can also formulate it as a circular calculation by solving the ideal gas law for T and the Antoine equation for P:

\[ T = \frac{MW \cdot V}{R \cdot m_g} \cdot P \]
\[ P = 10^{A - \frac{B}{C+T}} \]
(7.29)

In this way, we estimate a value of P, compute T from the first of Equations 7.29, and then compute P from the second. The equations are solved when the input value agrees with the output value. This is a circular calculation that involves two equations. Figure 7.45 presents the spreadsheet setup for this scheme and shows the results for the first calculation. Here, we have chosen 200 kPa as the initial pressure estimate.

We are concerned that the Pnew value is so much different than the initial P value. If we try 13.55 as the P value, the Pnew value is equal to zero. So, empirically, it seems that this formulation does not converge. If we run a case study on initial P values versus Pnew values using a data table, we can create a plot (Figure 7.45) that reveals the problem with this formulation. The initial estimate of 200 kPa evaluates to a low value for Pnew of about 13 kPa. The figure shows that this value is reflected off the 45°-line to become the next P value, and its evaluation is effectively zero. This is an example of a nonconvergent substitution scheme and reveals the cause of the instability. That is, the slope of the Pnew versus P line in the vicinity of the solution, where it crosses the 45°-line, is greater than one. A slope of less than one will converge, so we need to reformulate the problem.

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | Rgas | 8.314 | m³*kPa/(kmol*K) | V | 3 | m³ |
| 2 | MW | 18.02 | kg/kmol | mV | 4 | kg |
| 3 | A | 8.21 | | | | |
| 4 | B | 2354.7 | | P | 200.0 kPa | |
| 5 | C_ | 7.56 | | T | 325.1 K | |
| 6 | | | | Pnew | 13.55 kPa | |

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | Rgas | 8.314 | m³*kPa/(kmol*K) | V | 3 | m³ |
| 2 | MW | 18.02 | kg/kmol | mV | 4 | kg |
| 3 | A | 8.21 | | | | |
| 4 | B | 2354.7 | | P | 200 | kPa |
| 5 | C_ | 7.56 | | T =MW*V/Rgas/mV*P | K | |
| 6 | | | | Pnew =10^(A-B/(C+T)) | kPa | |

FIGURE 7.45 Spreadsheet setup for water liquid-vapor equilibrium circular calculation.