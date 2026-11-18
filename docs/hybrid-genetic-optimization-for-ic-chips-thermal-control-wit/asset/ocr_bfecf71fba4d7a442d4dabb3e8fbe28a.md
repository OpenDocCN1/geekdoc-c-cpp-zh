The objective is to determine the optimal arrangement of the IC chips among the 863,040 configurations. However, Equation 5.1 is based on 32 data points only. Hence, to minimize the error for the θ extrapolated values of all the 863,040 configurations, a robust optimization strategy (combined ANN and GA) is adopted which is discussed under Section 5.5.

# 5.4.2 Correlation for θ<sub>i</sub> in Terms of the IC Chip Positions on the Substrate Board (Z), Non-Dimensional Board Orientation (φ), and IC Chip Sizes (S)

A correlation is put forth for the non-dimensional temperature excess of each chip (θ<sub>i</sub>) of the configuration in terms of their position on the substrate board (Z), non-dimensional substrate board orientation (φ), and their sizes (S). The correlation is given in Equation 5.2.

θ<sub>i</sub> = 0.017 (1+Z)<sup>0.0366</sup> (1+cos∠)<sup>-0.079</sup> S<sup>1.279</sup> (5.2)

Equation 5.2 has a regression coefficient of 0.88, an RMS error of 0.038% and is valid for the following parameter ranges, 0.001458 ≤ θ<sub>i</sub> ≤ 0.005413; 0.105163 ≤ Z ≤ 19.54713; and 0 ≤ φ ≤ 0.1, 0.17455 ≤ S ≤ 0.35.

# 5.4.3 Correlation for Nusselt Number of the IC Chips in Terms of Fluid Reynolds Number and IC Chip's Size

As discussed in Figure 5.7, convective heat transfer plays a vital role in the cooling of the IC chips. Hence, a correlation is developed for the Nusselt number of the IC chips in terms of the fluid Reynolds number and the IC chip's size. The correlation is given in Equation 5.3.

Nu = 0.238(1+Re)<sup>0.786</sup> S<sup>-0.83</sup> (5.3)

Equation 5.3 has a regression coefficient of 0.92, an RMS error of 0.37%, and is valid for 1.251 ≤ Re ≤ 2,751, 0.17455 ≤ S ≤ 0.35, and 137 ≤ Nu ≤ 631. Figure 5.10 shows the Nusselt number variation of the IC chips with the fluid Reynolds number for all the configurations, which shows that the Nusselt number improves with the increase in Reynolds number, and the IC chip U7 has the highest Nusselt number. Equation 5.3 is used to predict the Nusselt number of the IC chips based on their size and fluid Reynolds number. Figure 5.11 shows the parity plot between the Nu<sub>exp</sub> and Nu<sub>corr</sub> and it suggests that both the data agree within 15% error.