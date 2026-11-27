![](bbox=[0.13, 0.09, 0.87, 0.46])

# FIGURE 7.46 Graphical depiction of circular calculation.

For a general implicit relationship, x = g(x), the requirement for a convergent solution is (Chapra and Canale 2020)

$$ \left| \frac{dg}{dx} \right|_{x=x_0} < 1 $$ (7.30)

To obtain another formulation, we solve the second of Equations 7.28 for T and the first for P. The result is

$$ T = \frac{B}{A - \log_{10} P} - C $$ $$ P = \frac{R \cdot n \cdot V}{MW \cdot V - T} $$ (7.31)

We can modify the spreadsheet shown in Figure 7.45 to implement this scheme, and the result is depicted in Figure 7.47.

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| Rgas | 8.314 | m^3*kPa/(kmol*K) | V | 3 | m^3 |
| MW | 18.02 | kg/kmol | mV | 4 | kg |
| A | 8.21 | | | | |
| B | 2354.7 | | | | |
| C | -381.62 | | T | 200.00 | kPa |
| C | 7.56 | | P | 200.00 | kPa |
| | | | Prew | 240.49 | kPa |

| D | E | F |
|---|---|---|
| V 3 | m^3 | |
| mV 4 | kg | |
| T | | |
| P 200 | kPa | |
| P=T/(A-LOG10(P))-C | kPa | |
| Prew=T*Rgas*m/(MW*V)*T | kPa | |

# FIGURE 7.47 Modified formulation for circular calculation.