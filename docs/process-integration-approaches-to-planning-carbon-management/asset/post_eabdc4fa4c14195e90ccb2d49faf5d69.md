

### 4.2 Graphical Targeting Technique for Carbon Capture

Established techniques for carbon capture such as pre- and post-combustion systems may be applied via retrofit to existing fossil fuel-fired power plants that emit CO2. Note that installation of these systems incurs high capital cost and partial parasitic loss of the power plant output. The latter effect implies loss of revenue from electricity sales, and thus higher generation cost. It also entails reduced thermal efficiency of the power plants.

In this section, the carbon capture planning diagram (CCPD) is outlined. The latter is extended from the energy planning pinch diagram (EPPD) introduced in Chapter 4. In particular, only the source composite curve of the EPPD is plotted. For a given overall emission limit of the power generation sector, the CCPD may be used to determine the minimum extent of retrofit, as well as the minimum amount of compensatory power that is required to fulfil the energy demands of the system.

Procedure for targeting using the CCPD is given as follows.

- i. Arrange the energy sources in ascending order based on their carbon intensity. Plot the source composite curve. The vertical distance of the latter corresponds to the total CO2 emission load from the energy sources ($\Delta M_T$, Figure 4.2a).

- ii. Determine the CO2 load removal ($\Delta M_R$) based on the removal ratio (RR) of the carbon capture system, using Equation 4.1.

$\Delta M_R = \frac{\Delta M_T - \Delta M_L}{RR}$ (4.1)

where $\Delta M_L$ is the maximum allowable CO2 emission load. Two horizontal lines are added on the source composite curve to indicate the exact locations of $\Delta M_R$ and $\Delta M_L$, respectively, as shown in Figure 4.2a.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_57_0.png)

FIGURE 4.2 (a and b) CCPD for targeting carbon capture system.

- iii. The minimum extent of retrofit ($F_{RET}$) for the carbon capture system is then calculated from Equation 4.2 that follows.

$F_{RET} = \sum_i F_{RET,i} = \sum_i \frac{\Delta M_{R,i}}{C_{s,i}}$

where $F_{RET,i}$, $\Delta M_{R,i}$ and $C_{s,i}$ are minimum extent of retrofit, CO2 load removal, and carbon intensity of source i, respectively.

- iv. The compensatory power ($F_{COMP}$) of the carbon capture system is next determined using Equation 4.3.

$F_{COMP} = F_{RET} X$

where X is the parasitic energy loss ratio of the carbon capture system. For purposes of preliminary planning, this ratio is assumed to be constant for all power plants in the system.

- v. A revised CCPD may be plotted to show the source composite curve that achieves the final CO2 emission limit (see Figure 4.2b).

### Example 4.1 Graphical Targeting Technique for Carbon Capture Example (Tan et al., 2009)

This example is based on the power generation sector of the Philippines in 2007. As shown on Table 4.1, coal, natural gas, and renewables were the three major power sources for the power generation sector in the Philippines. However, due to the fossil fuel sources (i.e., coal, oil, and natural gas), the total CO2 emission ($\Delta M_T$) of the country is estimated at 31.2 Mt/y (see last cell). A CO2 emission limit ($\Delta M_L$) is taken as 15 Mt/y. It is assumed that the RR of the carbon capture unit as 0.85, while the parasitic energy loss ratio (X) for this case as 0.15.

Following steps i and ii of the targeting procedure, the resulting CCPD is shown in Figure 4.3. The CO2 load removal ($\Delta M_R$) is determined using Equation 4.1 as 19.1 Mt/y (= (31.2-15)/0.85 Mt/y). This means that CO2 load emitted from coal power plant (16.8 Mt/y, see Table 4.1) is to be completely captured, while the remaining CO2 load 2.3 Mt/y

| Source i | Energy, $F_{s,i}$ (TWh/y) | Carbon Intensity, $C_{s,i}$ (Mt/TWh) | CO2 Emission, $E_{s,i}$ (Mt/y) |
| :--- | :--- | :--- | :--- |
| Renewables | 18.0 | 0 | 0 |
| Natural gas | 19.2 | 0.5 | 9.6 |
| Oil | 6.0 | 0.8 | 4.8 |
| Coal | 16.8 | 1.0 | 16.8 |
| Total | 60.0 | | 31.2 |

![](img/8adab9bc7be9df1b08268a6fdda6ef51_59_0.png)

FIGURE 4.3 CCPD for Example 4.1.

(= 19.1–16.8 Mt/y) is to be captured from oil power plants. Hence, Equation 4.2 (step iii) is next followed to determine the minimum extent of retrofit for these sources, i.e., 16.8 TWh/y (= 16.8 Mt/y / 1 Mt/TWh) for coal power plant, 2.9 TWh/y (= 2.3 Mt/y / 0.8 Mt/TWh) for oil power plant, respectively. In other words, the overall minimum extent of retrofit ($F_{RET}$) can be determined as 19.7 TWh/y (= 16.8 + 2.9 TWh/y). Next, the compensatory power ($F_{COMP}$) may be calculated with Equation 4.3 in step iv as 2.95 TWh/y (= 19.7 x 0.15 TWh/y). A revised CCPD is also plotted to show the final targets of the carbon capture system (Figure 4.4).

![](img/8adab9bc7be9df1b08268a6fdda6ef51_59_1.png)

FIGURE 4.4 Revised CCPD for Example 4.1.

### 4.3 Automated Targeting Model (ATM) for Carbon Capture

The ATM in Chapter 3 may be extended for the targeting of carbon capture system. The basic structure of the ATM is shown in Table 4.2. Steps to perform targeting using the ATM are given as follows (Ooi et al., 2013).

- i. Carbon intensity for retrofitted energy source \(i\) (\(C_{R,i}\)) is determined using Equation 4.4. Note that due to power losses, carbon intensities of the retrofitted sources are no longer identical as those prior to carbon capture.

\(C_{R,i} = \frac{C_i(1-RR_i)}{1-X_i} \quad \forall i\) (4.4)

- ii. Carbon intensity (\(C_i\)) for all energy sources (which include compensatory power, as well as retrofitted and non-retrofitted sources) and demand are arranged in ascending order, in column 1 (see Table 4.2). For this case, energy demand corresponds to the total requirement of the power generation sector. An arbitrary large value is added at the last level \(n\) to facilitate calculation. The difference between adjacent levels of intensity is then calculated in column 2.

- iii. In column 3, the total power requirement (\(F_P\)) is located at its intensity level.

- iv. The original energy output of the sources (\(F_{S,i}\)) and those to be retrofitted (\(F_{Ret,i}\)) are located at their respectively intensity levels, in columns 4 and 5, respectively. Note that due to power losses (X), the retrofitted sources will have less power output (indicated by \(F_{Ret,i} (1-X_i)\)). New constraints are added to ensure the amount of sources to be retrofitted will take non-negative values (Equation 4.5) and are bound to their maximum output values (Equation 4.6).

$F_{Ret,i} \ge 0 \quad \forall i$

$F_{Ret,i} \le F_{S,i} \quad \forall i$

| \(C_k\) | \(\Delta C_k\) | \(F_P\) | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i}\) | \(F_{NS,k}\) | \(F_{Net,k}\) | \(\delta_k\) | \(\varepsilon_k\) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| \(C_1\) | | | \(\Sigma_i F_{S,i}\) | | \(F_{NS,1}\) | \(F_{Net,1}\) | \(\delta_1 = 0 \Downarrow\) | \(\varepsilon_1 = 0 \Downarrow\) |
| \(C_2\) | \(\Delta C_1\) | \(F_P\) | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i} (1-X)\) | \(F_{NS,2}\) | \(F_{Net,2}\) | \(\delta_1 \Downarrow\) | \(\varepsilon_1 \Downarrow\) |
| \(\vdots\) | \(\Delta C_2\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\delta_2\) | \(\vdots\) |
| \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) | \(\vdots\) |
| \(C_{n-1}\) | ... | ... | \(\Sigma_i F_{S,i}\) | \(\Sigma_i F_{Ret,i}\) | \(F_{NS,k}\) | \(F_{Net,k}\) | \(\delta_{n-1} \Downarrow\) | \(\varepsilon_{n-1} \Downarrow\) |
| \(C_n\) | \(\Delta C_{n-1}\) | ... | ... | ... | ... | ... | ... | \(\varepsilon_n \Downarrow\) |

- v. The net source in column 6 ($F_{NS,i}$) takes into account the net amount of energy at each intensity level, ($F_{NS,i}$), and is determined with Equation 4.7.

$F_{NS, k} = \begin{cases} F_{S,i} + F_{Ret,i} (1-X_i) & \forall \text{ retrofitted source} \\ F_{S,i} - F_{Ret,i} & \forall i \end{cases}$

- vi. In column 7, the net energy for each level k ($F_{Net,k}$) is determined from the difference between the total energy sources with the total power requirement, given as in Equation 4.8.

$F_{Net,k} = F_{NS,k} - F_P \quad \forall k$

- vii. In column 8, the cumulative energy at interval k ($\delta_k$) is determined using Equation 4.9, which then forms the energy cascade.

$\delta_k = \begin{cases} 0 & k=0 \\ \delta_{k-1} + F_{Net,k} & k \ge 1 \end{cases}$

- viii. In column 9, the cumulative emission load of level k ($\varepsilon_k$) is calculated following Equation 4.10. This forms the emission load cascade.

$\varepsilon_k = \begin{cases} 0 & k=1 \\ \varepsilon_{k-1} + \delta_{k-1} \Delta C_{k-1} & k \ge 2 \end{cases}$

To ensure feasible load cascade, the constraint in Equation 4.11 is added to ensure that all residual loads must take non-negative values, except the residual load at level 1 (which has been set to zero following Equation 4.10).

$\varepsilon_k \ge 0 \quad k \ge 2$

- ix. The objective of the problem is set to minimize the compensatory power ($F_{COMP}$):

Minimize $F_{COMP}$

The use of ATM for targeting the carbon capture system is shown next using two examples.

