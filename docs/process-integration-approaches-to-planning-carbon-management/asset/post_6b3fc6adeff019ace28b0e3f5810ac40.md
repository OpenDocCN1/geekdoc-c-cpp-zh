
| $C_k$ | $\Delta C_k$ | $\Sigma_k F_{D,j}$ | $\Sigma_k F_{S,i}$ | $F_{Net,k}$ | $\text{Cum. } F_{Net,k}$ | $\Delta E_k$ | $\text{Cum. } \Delta E_k$ | $F_{\text{RE},k}$ |
|---|---|---|---|---|---|---|---|---|
| $C_1$ | $\Delta C_1$ | $\Sigma_1 F_{D,j}$ | $\Sigma_1 F_{S,i}$ | $F_{Net,1}$ | | $\downarrow$ | $\text{Cum. } \Delta E_1 = 0$ | $F_{\text{RE},1} = 0$ |
| $C_2$ | $\Delta C_2$ | $\Sigma_2 F_{D,j}$ | $\Sigma_2 F_{S,i}$ | $F_{Net,2}$ | $\text{Cum. } F_{Net,1}$ | $\Delta E_2$ | $\text{Cum. } \Delta E_2$ | $F_{\text{RE},2}$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ |
| $C_{k-1}$ | $\Delta C_{k-1}$ | $\Sigma_{k-1} F_{D,j}$ | $\Sigma_{k-1} F_{S,i}$ | $F_{Net,k-1}$ | $\text{Cum. } F_{Net,k-1}$ | $\Delta E_{k-1}$ | $\text{Cum. } \Delta E_{k-1}$ | $F_{\text{RE},k-1}$ |
| $C_k$ | | | | $F_{Net,k} (= F_{EX})$ | | $\text{Cum. } \Delta E_k$ | | $F_{\text{RE},k}$ |

- In column 6, the net energy is added to that at the next level to obtain the *cumulative energy* at interval $k$ ($\text{Cum. } F_{Net,k}$), which then forms the energy cascade. The last entry of this column indicates the *excess energy* ($F_{\text{EX}}$) of the system.

- In column 7, the emission load for each interval $k$ ($\Delta E_k$) is calculated; the latter is given as the product of cumulative energy with two adjacent intensity levels, following Equation 3.2.

\(\Delta E_k = \text{Cum. } F_{Net,k} (C_{k-1} - C_k) \quad \forall k\) (3.2)

- In column 8, the cumulative emission load of level $k$ ($\text{Cum. } \Delta E_k$) is calculated following Equation 3.3. This forms the *emission load cascade*. For a feasible load cascade, there should be no negative $\text{Cum. } \Delta E_k$ value in this column. In other words, the $\text{Cum. } \Delta E_k$ value can only take positive value, or zero; the latter indicates a pinch point.$^1$

\(\text{Cum. } \Delta E_k = \begin{cases} 0 & k=1 \\ \Delta E_{k-1} + \text{Cum. } \Delta E_{k-1} & k \ge 2 \end{cases}\) (3.3)

When negative values are observed for $\text{Cum. } \Delta E_k$ go to steps vii and viii, else to step ix.

- When there are negative $\text{Cum. } \Delta E_k$ values being observed in column 8, the emission load cascade is considered infeasible. Hence, carbon-neutral or low-carbon (renewable) energy is to be added at the first entry in column 6. In order to determine the amount of renewable energy needed for each level $k$ ($F_{\text{RE},k}$), Equation 3.4 is to be used. In principle, the renewable energy needed for each level $k$ is determined by dividing the Cum. $\Delta E_k$ values (in column 8) by the difference between intensity level $k$ with that of the renewable energy; the calculated values are summarized in column 9.

$F_{RE, k} = \begin{cases} 0 & k=1 \\ \frac{\text{Cum. } \Delta E_k}{C_k - C_{RE}} & k \ge 2 \end{cases}$ (3.4)

- The absolute value of the minimum (i.e., largest deficit) value among those in column 9 is taken as the renewable energy target for the system ($F_{RE}$), following Equation 3.5. This amount of renewable energy is to be used for the first entry in the energy cascade in column 6. Steps iv–vi are repeated to construct the *feasible load cascade*.

$F_{RE} = | \min_k F_{RE, k} |$ (3.5)

- For cases with negative value observed for $F_{EX}$, the energy cascade is *infeasible*. Additional energy (in the form of renewables) needs to be added to the system to restore the feasibility. The amount of renewable energy ($F_{RE}$) to be added is given as the absolute value of $F_{EX}$ following Equation 3.6. The energy cascade is reconstructed using this renewable energy target ($F_{RE}$) that is located as the first entry.

$F_{RE} = | F_{EX} |$ (3.6)

The overall procedure is summarized in a flowchart in Figure 3.1.

## Example 3.1 Algebraic Targeting Technique for Illustrative Example (Tan and Foo, 2017)

Example 2.1 is revisited to demonstrate the algebraic targeting technique. Data for the example are found in Table 2.1. Following steps i–ii, the energy demands and sources are located according to their respective carbon intensity levels; the latter has been arranged in ascending order, with an arbitrary large value ($C_k = 10$) added at the last level. The net energy is then calculated for each level $k$ ($F_{net, k}$), following step iii. In step iv, the energy cascade is constructed from the cumulative energy values across the intervals. The last entry of the energy cascade indicates that the system has an excess energy of 50 TWh/y.

We next proceed to calculate the emission load for each interval $k$ (step v) and then to construct the emission load cascade (step vi). As shown in Table 3.2(a), the first three entries in the emission load cascade are observed to have negative values, i.e., an infeasible load cascade. We then move to steps vii and viii to identify the renewable energy target ($F_{RE}$) that later corresponds to the largest deficit value identified at the intensity level of 0.5 Mt/TWh, i.e., 100 TWh/y. Steps iv–vi are then repeated

![](img/8adab9bc7be9df1b08268a6fdda6ef51_42_0.png)

FIGURE 3.1 Flowchart for algebraic targeting procedure.

to construct the feasible load cascade given as in Table 3.2(b). The latter also shows that the excess energy ($F_{EX}$) is identified from the last entry in column 5, i.e. 150 TWh/y. Both renewable and excess energy targets are identified to those found using the graphical technique (i.e., energy planning pinch diagram – EPDD) in Chapter 2 (see Figure 2.3). Table 3.2(b) also shows that the pinch ($P_{PIN}$) is located from the intensity level of 0.5 Mt/TWh, where zero cumulative emission load is found.

## Example 3.2 Algebraic Targeting with Spreadsheet for Classical Example (Tan and Foo, 2007)

The algebraic targeting technique is conveniently implemented in a spreadsheet tool. Figure 3.2 shows the snapshot for such implementation on Microsoft Excel, for a classical example from Tan and Foo (2007). Data for the example are found in Table 2.2. For this case, it is assumed that carbon-neutral energy resource is used, i.e., with no carbon intensity ($C_{RE} = 0$). As shown in Figure 3.2, steps i–iii of the targeting technique are carried out in columns 1–5 of the spreadsheet. Columns 6–9 of the spreadsheet show the infeasible cascades (steps iv–vi) as negative values are observed in the emission load cascade. Hence, steps vii–viii are followed to determine the minimum renewable target of the system, as implemented in columns 10–12 of the spreadsheet in Figure 3.2. The minimum renewable and minimum excess energy targets are determined as 813,333 and 413,333 TJ, respectively, in the first and last entries in column 10 (Figure 3.2).

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma F_{D,j}$ (TWh/y) | $\Sigma F_{S,i}$ (TWh/y) | $F_{Net,k}$ (TWh/y) | Cum. $F_{S,0,k}$ (TWh/y) | $\Delta E_k$ (Mt/y) | Cum. $\Delta E_k$ (Mt/y) | $F_{RE,k}$ (TWh/y) |
|---|---|---|---|---|---|---|---|---|
| (a) | | | | | | | | |
| 0 | | | | | 0 | | | |
| 0.25 | 0.25 | | | | 0 | | | |
| 0.25 | 0.25 | 200 | | -200 | -200 | -50 | | |
| 0.50 | 0.50 | | 200 | 200 | | | -50 | -100 |
| 1.00 | 0.50 | 100 | | -100 | 0 | 0 | -50 | -50 |
| 1.50 | 0.50 | | 150 | 150 | -100 | -50 | -100 | -66.7 |
| 10.00 | 8.50 | | | | 50 ($F_{EX}$) | 425 | 325 | 32.5 |

| $C_k$ (Mt/TWh) | $\Delta C_k$ (Mt/TWh) | $\Sigma F_{D,j}$ (TWh/y) | $\Sigma F_{S,i}$ (TWh/y) | $F_{Net,k}$ (TWh/y) | Cum. $F_{S,0,k}$ (TWh/y) | $\Delta E_k$ (Mt/y) | Cum. $\Delta E_k$ (Mt/y) | $F_{RE,k}$ (TWh/y) |
|---|---|---|---|---|---|---|---|---|
| (b) | | | | | | | | |
| 0 | | | | | 100 ($F_{RB}$) | | | |
| 0.25 | 0.25 | 200 | | -200 | 100 | | 25 | |
| 0.50 ($C_{P,0}$) | 0.50 | | 200 | 200 | -100 | -25 | | 0 |
| 1.00 | 0.50 | 100 | | -100 | 100 | 50 | | 50 |
| 1.50 | 0.50 | | 150 | 150 | 0 | 0 | | 50 |
| 10.00 | 8.50 | | | | 150 ($F_{EX}$) | 1,275 | | 1,325 |

| $C_T$ (T/2) | $\Delta C$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $F_{min}$ (T/2) | Inflexible cascade $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) | $F_{min}$ (T/2) | Flexible cascade $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 20 | | | 0 | 0 | 0 | 0 | 0 | 813,333 | | Minimum renewable target | |
| 20 | 30 | 1,000,000 | -1,000,000 | 0 | 0 | 30,900,000 | 0 | 0 | 813,333 | 1626,668 | 15,364,667 | |
| 30 | 30 | 400,000 | -400,000 | -1,400,000 | -1,400,000 | -30,000,000 | -400,000 | -400,000 | -146,667 | -2,913,333 | 10,644,667 | |
| 35 | 5 | | 200,000 | 200,000 | -1,200,000 | -1,200,000 | -17,000,000 | -475,777 | -346,667 | -1,933,333 | 7,731,333 | |
| 75 | 20 | | 800,000 | 800,000 | -1,200,000 | -1,400,000 | -41,000,000 | -813,333 | -346,667 | -1,733,333 | 6,000 | |
| 100 | 25 | | | -400,000 | -400,000 | -1,500,000 | -1,500,000 | -71,000,000 | -710,000 | -184,667 | -193,333 | 10,333,333 |
| 100 | 5 | 600,000 | | 600,000 | -1,000,000 | -1,500,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 105 | | | 600,000 | 600,000 | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 500 | 4895 | | | | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |

FIGURE 3.2 Algebraic targeting technique with MS Excel (with carbon-neutral renewables).

One may also compare the targets found using the graphical technique in Chapter 2. The EPDD in Figure 2.5 shows less accurate targets due to its graphical nature. This limitation is now overcome by the spreadsheet tool.

We next demonstrate the case where low-carbon renewables are shown ($C_{RE} = 16.5$) and the snapshot for such implementation is shown in Figure 3.3, with all steps identical to those for the case with carbon-neutral resource. As shown, the minimum renewable and minimum excess energy targets are determined as 1,042,735 and 642,735 TJ, given in the first and last entries in column 10 (Figure 3.3), respectively.

We once again notice that the targets determined through the algebraic technique are more accurate than those determined using the graphical technique, i.e., EPDD (Figure 2.6).

| $C_T$ (T/2) | $\Delta C$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $\Sigma F_P$ (T/2) | $F_{min}$ (T/2) | Inflexible cascade $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) | $F_{min}$ (T/2) | Flexible cascade $C_{in} - F_{min}$ (T) | $\Delta C$ (t) | $C_{in} - \Delta C$ (t) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 16.5 | 3.5 | | | 0 | 0 | 1,042,735 | | | Minimum renewable target | | | |
| 20 | 30 | 1,000,000 | -1,000,000 | 0 | 0 | 30,900,000 | 0 | 0 | 1,042,735 | 1,042,735 | 1,499,773 | |
| 30 | 30 | 400,000 | -400,000 | -1,400,000 | -1,400,000 | -30,000,000 | -400,000 | -400,000 | 1,042,735 | 1,042,735 | 1,499,773 | |
| 35 | 5 | | 200,000 | 200,000 | -1,200,000 | -1,200,000 | -17,000,000 | -475,777 | -346,667 | -1,933,333 | 7,731,333 | |
| 75 | 20 | | 800,000 | 800,000 | -1,200,000 | -1,400,000 | -41,000,000 | -813,333 | -346,667 | -1,733,333 | 6,000 | |
| 100 | 25 | | | -400,000 | -400,000 | -1,500,000 | -1,500,000 | -71,000,000 | -710,000 | -184,667 | -193,333 | 10,333,333 |
| 100 | 5 | 600,000 | | 600,000 | -1,000,000 | -1,500,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 105 | | | 600,000 | 600,000 | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |
| 500 | 4895 | | | | -400,000 | -1,900,000 | -24,000,000 | -725,110 | -214,667 | -491,333 | 6,400,000 | |

FIGURE 3.3 Algebraic targeting technique with MS Excel (with low-carbon resource).
