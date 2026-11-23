$k$ is determined by dividing the Cum. $\Delta E_k$ values (in column 8) by the difference between intensity level $k$ with that of the renewable energy; the calculated values are summarized in column 9.

$F_{RE, k} = \begin{cases} 0 & k=1 \\ \frac{\text{Cum. } \Delta E_k}{C_k - C_{RE}} & k \ge 2 \end{cases}$ (3.4)

viii. The absolute value of the minimum (i.e., largest deficit) value among those in column 9 is taken as the renewable energy target for the system ($F_{RE}$), following Equation 3.5. This amount of renewable energy is to be used for the first entry in the energy cascade in column 6. Steps iv–vi are repeated to construct the *feasible load cascade*.

$F_{RE} = | \min_k F_{RE, k} |$ (3.5)

ix. For cases with negative value observed for $F_{EX}$, the energy cascade is *infeasible*. Additional energy (in the form of renewables) needs to be added to the system to restore the feasibility. The amount of renewable energy ($F_{RE}$) to be added is given as the absolute value of $F_{EX}$ following Equation 3.6. The energy cascade is reconstructed using this renewable energy target ($F_{RE}$) that is located as the first entry.

$F_{RE} = | F_{EX} |$ (3.6)

The overall procedure is summarized in a flowchart in Figure 3.1.

# Example 3.1 Algebraic Targeting Technique for Illustrative Example (Tan and Foo, 2017)

Example 2.1 is revisited to demonstrate the algebraic targeting technique. Data for the example are found in Table 2.1. Following steps i–ii, the energy demands and sources are located according to their respective carbon intensity levels; the latter has been arranged in ascending order, with an arbitrary large value ($C_k = 10$) added at the last level. The net energy is then calculated for each level $k$ ($F_{net, k}$), following step iii. In step iv, the energy cascade is constructed from the cumulative energy values across the intervals. The last entry of the energy cascade indicates that the system has an excess energy of 50 TWh/y.

We next proceed to calculate the emission load for each interval $k$ (step v) and then to construct the emission load cascade (step vi). As shown in Table 3.2(a), the first three entries in the emission load cascade are observed to have negative values, i.e., an infeasible load cascade. We then move to steps vii and viii to identify the renewable energy target ($F_{RE}$) that later corresponds to the largest deficit value identified at the intensity level of 0.5 Mt/TWh, i.e., 100 TWh/y. Steps iv–vi are then repeated