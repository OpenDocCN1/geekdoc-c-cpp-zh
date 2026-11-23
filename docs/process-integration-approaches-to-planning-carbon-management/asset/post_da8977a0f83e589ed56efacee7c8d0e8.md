
The results of LINGO are shown as follows:

```
Global optimal solution found.
Objective value: 0.2277333E+41
Infeasibilities: 0.000000
Total solver iterations: 7
Elapsed runtime seconds: 0.18
```

```
Model Class: LP
Model Variables:
Total variables: 20
Nonlinear variables: 0
Integer variables: 0
```

```
Total constraints: 29
Nonlinear constraints: 0
```

```
Total nonzeros: 56
Nonlinear nonzeros: 0
```

| Variable | Value |
|---|---|
| FRE1 | 81333.3 |
| CRE1 | 28000.00 |
| FRE2 | 0.000000 |
| CRE2 | 31000.00 |
| D0 | 81333.3 |
| D1 | 81333.3 |
| D2 | 81333.3 |
| D3 | -186666.7 |
| D4 | -586666.7 |
| D5 | -386666.7 |
| D6 | 41333.3 |
| D7 | -186666.7 |
| D8 | 41333.3 |
| FREX | 41333.3 |
| E1 | 0.000000 |
| E2 | 13420.00 |
| E3 | 16266.67 |
| E4 | 10666.67 |
| E5 | 77333.33 |
| E6 | 0.000000 |
| E7 | 10333.33 |
| E8 | 9400.000 |
| E9 | 2032667. |

The solution from LINGO indicates that the minimum cost for the problem is determined as $22,773 million, with ATM result shown in Table 3.6. For this case, only one renewable energy, i.e., hydropower is to be used, with minimum amount of 813333 TJ (FRE1), while the excess energy targets are determined as 413333 TJ (FRE8); these are identical with those determined in Examples 3.2 and 3.3 (minimum amount solution). Besides, the pinch point occurs at residual load at level 6 (εL), where zero load is observed.

| $C_k ($/TJ) | $\Delta C_k ($/TJ) | $\Sigma F_{D_k} (TJ)$ | $\Sigma F_{S_k} (TJ)$ | $F_{Net_k} (TJ)$ | $\delta_k (TJ)$ | $e_k (\times 1,0000)$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | | | | 0 | $\delta_1 = F_{RE1} = 813,333 \downarrow$ | $e_1 = 0$ |
| 16.5 | | | $F_{RE2} = 0$ | $F_{RE2} = 0$ | $\delta_1 = 813,333 \downarrow$ | $\downarrow$ |
| 20 | | 1,000,000 | | -1,000,000 | $\delta_2 = 813,333 \downarrow$ | $e_2 = 13,420$ |
| 50 | 30 | 400,000 | | -400,000 | $\delta_3 = -186,666 \downarrow$ | $e_3 = 16,266$ |
| 55 | 5 | | 200,000 | 200,000 | $\delta_4 = -586,666 \downarrow$ | $e_4 = 10,666$ |
| 75 | 20 | | 800,000 | 800,000 | $\delta_5 = -386,666 \downarrow$ | $e_5 = 7,733$ |
| 100 | 25 | 600,000 | | -600,000 | $\delta_6 = 413,333 \downarrow$ | $e_6 = 0 (pinch)$ |
| 105 | 5 | | 600,000 | 600,000 | $\delta_7 = -186,666 \downarrow$ | $e_7 = 10,333$ |
| 5,000 | 4,895 | | | | $\delta_8 = 413,333 (F_{EX})$ | $e_8 = 9,400$ |
| | | | | | | $e_9 = 2,032,667$ |

We may repeat the ATM by changing the unit price for biodiesel, in order to determine the effect of biodiesel price on the overall cost. The summary is shown in Figure 3.5, which shows that only when the biodiesel price is lower than 21,000 $/TJ, biodiesel will be considered for use. In other words, hydropower will be utilized, with the overall cost being at $ 22,773 million when the biodiesel price is higher than 21,000 $/TJ. Besides, note that higher amount of biodiesel (1,042,735 TJ) will have to be used as compared to that for hydropower (813,333 TJ), even though the overall cost is lower. These insights are very useful for practical energy planning scenario.

### 3.3 Conclusions

The algebraic targeting technique and ATM presented in this chapter serve as complementary tools for the graphical technique in Chapter 3. In particular, the algebraic targeting technique may be used to determine accurate targets for a carbon-constrained energy planning problem, and is

![](img/8adab9bc7be9df1b08268a6fdda6ef51_52_0.png)

FIGURE 3.5
Effect of energy and overall cost versus biodiesel price.⁴

conveniently implemented using a spreadsheet. The ATM, on the other hand, is an optimization-based algorithm that allows the targeting steps to be performed in a commercial optimization software.

## Further Reading

The algebraic targeting technique and ATM presented in this chapter may also be extended to other environmental footprints, such as water (Tan et al., 2009) and land footprints (Foo et al., 2008). Such extensions have been demonstrated for graphical technique in Chapter 2. The algebraic targeting technique can also be revised to cater multiple renewable energy resources, where priority cost may be used to determine the sequence of renewable energy sources to be used (see Chapter 7 for the case study in India). Besides, the ATM may be extended into segregated targeting where resources are dedicated for a specific application (Lee et al., 2009).

## References

- Chandrayan, A., Bandyopadhyay, S. 2014. Cost optimal segregated targeting for resource allocation networks. Clean Technologies and Environmental Policy, 16, 455–465.
- Foo, D. C. Y., Tan, R. R., Ng, D. K. S. 2008. Carbon and footprint-constrained energy sector planning using cascade analysis technique. Energy, 33(10), 1480–1488.
- Lee, S. C., Ng, D. K. S., Foo, D. C. Y., Tan, R. R. 2009. Extended Pinching Targeting Techniques for Carbon-Constrained Energy Sector Planning. Applied Energy, 86(1), 60–67.
- Tan, R. R., Foo, D. C. Y. 2007. Pinch analysis approach to carbon-constrained energy sector planning. Energy, 32(8), 1422–1429.
- Tan, R. R., Foo, D. C. Y., Aviso, K. B., Ng, D. K. S. 2009. The use of graphical pinch analysis for visualizing water footprint constraints in biofuel production. Applied Energy, 86, 605–609.
- Tan, R. R., Foo, D. C. Y. 2017. Energy sector planning with footprint constraints. In Abraham, M. A. (Ed.), Encyclopedia of Sustainable Technologies. Elsevier, Amsterdam, pp. 231–237.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_54_0.png)

Taylor & Francis Group

http://taylorandfrancis.com

## Pinch Analysis Techniques for Carbon Capture and Storage (CCS)

In this chapter, several pinch analysis techniques developed for the planning of CO2 capture and storage (CCS) will be outlined. Such systems will be needed in the near future in order to stabilize climate to safe levels (Hazeldine et al., 2018). In common technical usage, “carbon” and “CO2” in CCS are often used interchangeably, and a similar terminology convention will be adopted here. As the name indicates, CCS consists of two sub-systems. CO2 capture refers to isolation of a relatively pure CO2 stream from various industrial processes, while CO2 storage refers to the final disposal of the previously captured CO2 in a secure, naturally occurring geological reservoir. Geological storage sites also include formations such as saline aquifers and depleted hydrocarbon reservoirs.

In this chapter, it is also assumed that CCS certainly to CO2 emissions from the combustion products of thermal power plants. Pinch analysis techniques that are applied to two CCS subproblems, i.e., CO2 capture and CO2 storage are discussed. As with earlier chapters, the main philosophy of pinch analysis is to set performance targets for these sub-systems.

### 4.1 Carbon Capture and Storage – An Overview

Two major classes of technologies are used for carbon capture (Davison et al., 2001). First, pre-combustion capture relies on gasification of fuel (e.g. coal) and using water gas shift reaction to produce a gas mixture rich in hydrogen (H2) and CO2. The latter is separated via compression and cooling, and the remaining H2 is used as fuel. Alternatively, in post-combustion capture, CO2 can be captured directly from combustion products using techniques such as amine absorption. In such cases, the main problem is to separate the CO2 from the rest of the flue gas, which contains a high level of N2 from ambient air. Other alternative schemes that do not belong to pre- or post-combustion capture categories involve combustion of fuel in the absence of nitrogen (N2), such as oxyfuel combustion (combustion in a mixture of O2 and recycled CO2)

and chemical looping combustion. In general, there will be an energy penalty incurred by the CO2 capture process. If a power plant is retrofitted to allow CO2 capture, a fraction of its previous electricity output will be lost due to this parasitic load. Thus, the energy balance impacts of such retrofits need to be compensated by additional power generation capacity elsewhere in the grid (Tan et al., 2009).

Once point sources of CO2 have been retrofitted for capture, the problem arises on how to transport the CO2 to storage sites. When multiple CO2 sources and sinks are involved, the result is a source-sink matching problem that is structurally similar to a resource conservation network optimization problem (Foo, 2012). The fundamental problem in such cases is ensuring that CO2 balance constraints are met both on an annual basis and over the entire operating lifespan of the system. Thus, for a given set of CO2 sources and sinks, the maximum potential for sequestration can be determined at an early planning stage. Network topology constraints, such as pipeline branching or merging, can be introduced during later stages of planning.

More recently, there has been growing interest in the use of captured CO2 for various commercial applications (e.g. as a carbon-rich process feedstock in so-called CO2 capture and utilization (CCU) systems. At the macro-scale level, CCS and CCU can be integrated into CO2 capture, utilization, and storage (CCUS) systems. In such cases, CCS and CCU play complementary roles, with CCS contributing permanent carbon sequestration as its main benefit (Bruhn et al., 2016). A simplified schematic of an integrated CCUS network is shown in Figure 4.1. It can be seen that there are alternative options for reuse and final disposal or storage of captured CO2.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_56_0.png)

FIGURE 4.1 A macro-scale level perspective of CCUS systems.
