# TABLE 3.4 Basic Structure of ATM for Example 3.3

| $C_a$ (t/TJ) | $\Delta C_a$ (t/TJ) | $\Sigma_j F_{D_{aj}}$ (TJ) | $\Sigma_j F_{S_{aj}}$ (TJ) | $F_{Net_{a,i}}$ (TJ) | $\delta_a$ (TJ) | $r_a$ (t) |
|---|---|---|---|---|---|---|
| 0 | 20 | | | 0 | $\delta_1 = F_{100}$ | $\epsilon_1 = 0$ |
| | | | | | $\delta_1$ | $\epsilon_2$ |
| 20 | | 1,000,000 | | -1,000,000 | $\delta_2$ | $\epsilon_2$ |
| 50 | 30 | 400,000 | | -400,000 | $\delta_3$ | $\epsilon_3$ |
| 55 | 5 | | | | $\delta_4$ | $\epsilon_4$ |
| | | | 200,000 | 200,000 | $\delta_5$ | $\epsilon_5$ |
| 75 | 20 | | 800,000 | 800,000 | $\delta_6$ | $\epsilon_6$ |
| 100 | 25 | | | | $\delta_7$ | $\epsilon_7$ |
| | | 600,000 | | -600,000 | $\delta_8$ | $\epsilon_8$ |
| 105 | 5 | | | | $\delta_9$ | $\epsilon_9$ |
| | | | 600,000 | 600,000 | | |
| 5,000 | 4,895 | | | | $\delta_9 = F_{EX}$ | $\epsilon_9$ |

residual loads (for emission load cascade) in the last two columns are to be determined with the ATM via Excel Solver. The latter has the setup as shown in Figure 3.4, where the non-negative constraints (Equations 3.9 and 3.10) are incorporated. Since the ATM is an LP, the Simplex LP (solver) has been chosen.

![](bbox=[0.13, 0.63, 0.5, 0.85])

![](bbox=[0.52, 0.63, 0.87, 0.85])

# FIGURE 3.4 ATM for Example 3.3: (a) setup in spreadsheet and (b) setup in Solver.