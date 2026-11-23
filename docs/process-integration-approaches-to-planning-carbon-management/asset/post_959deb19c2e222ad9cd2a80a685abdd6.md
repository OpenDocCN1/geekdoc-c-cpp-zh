
However, the total levelized annual cost of nuclear power generation can be estimated to be 0.68 billion USD, which is less than the difference in the resulting electricity cost increase between scenarios 1 and 2 (see Figure 10.4). This indicates the economic benefit of nuclear energy in this specific case.

## 10.7 Conclusion

A mathematical model for optimal energy sector planning with CCS and renewables deployment has been developed in this chapter. The MILP model considers the energy demand to be met under carbon footprint, resource, and capacity constraints, with the objective of determining the optimal strategy to minimize the total electricity cost increase from CC retrofits and additional low-carbon energy sources. In addition, the model allows the selection of CC technologies for individual power generation units with compatibility considerations, based on the performance and cost parameters obtained through IECM simulation. A case study of Taiwan's electricity sector planning was used to illustrate the proposed approach. Two scenarios for the 2025 energy mix and the effect of increasing the capacity factor of gas-fired power plants were analyzed. The results show that using nuclear power (in scenario 2) reduces the additional costs to the sector. Such a model can thus be used to gain insights into regional, sectoral, or national energy planning and provide decision support for policy makers.

## Nomenclature

## Indices and Sets

| Symbol | Definition |
|---|---|
| \( i \in \mathbf{I} \) | low-carbon energy sources |
| \( i \in \mathbf{I}^{\text{ex}} \) | existing low-carbon energy sources |
| \( i \in \mathbf{I}^{\text{new}} \) | additional low-carbon energy sources |
| \( j \in \mathbf{J} \) | thermal power generation units |
| \( j \in \mathbf{J}_p \) | thermal power generation units in plant \( p \) |
| \( j \in \mathbf{J}^s \) | thermal power generation units to be retrofitted |
| \( k \in \mathbf{K} \) | CC technologies |
| \( p \in \mathbf{P} \) | thermal power plants |

## Parameters

| Symbol | Definition |
|---|---|
| \( C_i \) | carbon footprint of energy source \( i \) (kg CO\(_2\)e/kWh) |
| \( C_j \) | carbon footprint of generation unit \( j \) (kg CO\(_2\)e/kWh) |
| \( C_{jk} \) | carbon footprint of generation unit \( j \) after retrofitting with CC technology \( k \) (kg CO\(_{2e}\)/kWh) |
| \( CF_i \) | capacity factor of energy source \( i \) |
| \( CF_j \) | capacity factor of generation unit \( j \) |
| \( D \) | energy demand (GWh) |
| \( E^{lim} \) | carbon emissions limit (kt CO\(_{2e}\)) |
| \( G_i^{ex} \) | installed capacity of existing energy source \( i \) (GW) |
| \( G_i^{lim} \) | capacity limit for energy source \( i \) (GW) |
| \( G_j \) | installed capacity of generation unit \( j \) (GW) |
| \( G_{jk} \) | installed capacity of generation unit \( j \) after retrofitting with CC technology \( k \) (GW) |
| \( LCOE_i \) | levelized cost of electricity from energy source \( i \) (USD/kWh) |
| \( LCOE_j \) | levelized cost of electricity from generation unit \( j \) (USD/kWh) |
| \( LCOE_{jk} \) | levelised cost of electricity from generation unit \( j \) after retrofitting with CC technology \( k \) (USD/kWh) |
| \( M_{pk} \) | binary indicating the compatibility of CC technology \( k \) with plant \( p \) |
| \( R_i \) | energy output ratio of source \( i \) |
| \( R_j \) | energy output ratio of generation unit \( j \) |
| \( R_{jk} \) | energy output ratio of generation unit \( j \) after retrofitting with CC technology \( k \) |
| \( T \) | annual operating time (h) |
| \( U^{lim} \) | gas consumption limit (kt) |
| \( U_j \) | gas consumption of generation unit \( j \) (kg/kWh) |
| \( U_{jk} \) | gas consumption of generation unit \( j \) after retrofitting with CC technology \( k \) (kg/kWh) |

## Variables

| Symbol | Definition |
|---|---|
| \( e_j \) | final carbon emissions from generation unit \( j \) (kt CO\(_{2e}\)) |
| \( g_i^{ex} \) | installed capacity of additional energy source \( i \) (GW) |
| \( q_j^{lim} \) | full power output from generation unit \( j \) (GW) |
| \( u_j \) | total gas consumption of generation unit \( j \) (kt) |
| \( x_j \) | additional cost of retrofitting generation unit \( j \) (million USD) |
| \( y_{jk} \) | binary indicating the use of CC technology \( k \) for retrofitting generation unit \( j \) |
| \( y_{pk} \) | binary indicating the selection of CC technology \( k \) for plant \( p \) |

## References

- Atkins, M. J., Morrison, A. S., Walmsley, M. R. W. 2010. Carbon Emissions Pinch Analysis (CEPA) for emissions reduction in the New Zealand electricity sector. Applied Energy, 87, 982–987.
- Berkenpas, M. B., Fry, J. J., Kietzke, K., Rubin, E. S. 2018. IECM User Documentation: User Manual. The Integrated Environmental Control Model Team, Carnegie Mellon University, Pittsburgh, PA.
- Bureau of Energy. 2019a. Energy statistical annual reports. www.moeaboe.gov.tw/ECW/english/content/ContentLink.aspx?menu_id=1540.
- Bureau of Energy. 2019b. Greenhouse gases. www.moeaboe.gov.tw/ecw/populace/content/Submenu.aspx?menu_id=14.
- Bureau of Energy. 2019c. Policy & program. www.moeaboe.gov.tw/ECW/populace/content/Submenu.aspx?menu_id=48.
- Crilly, D., Zhelev, T., 2008. Emissions targeting and planning: An application of CO2 emissions pinch analysis (CEPA) to the Irish electricity generation sector. Energy, 33, 1498–1507.
- Environmental Protection Administration, 2019 Greenhouse gas reduction and management act. https://ghg.epa.gov.tw/greenhouse/greenhouse/greenhouse_page/23/Executive_Yuan. 2019. Government agency news www.ey.gov.tw/Page/A5E955EAA0487E81/3981b163-a464-4d63-8d03-5ecb2dbd943c.
- Hashim, H., Douglas, P. L., Mazzotti, A., Croiset, E., 2005. Optimization model for energy planning and CO2 emission considerations. Industrial & Engineering Chemistry Research, 44, 878–990.
- Haszeldine, R. S., Flude, S., Johnson, G., Scott, V., 2018. Negative emissions technologies and carbon capture and storage to achieve the Paris Agreement commitments. Philosophical Transactions of the Royal Society A: Mathematical, Physical and Engineering Sciences, 376.
- International Energy Agency (IEA). 2018. Key World Energy Statistics. IEA, Paris.
- IEA. 2013. Technology Roadmap: Carbon Capture and Storage. OECD/IEA, Paris.
- Muis, Z. A., Hashim, H., Manan, Z. A., Taha, F. M., Douglas, P. L. 2010. Optimal planning of renewable energy-integrated electricity generation schemes with CO2 reduction target. Renewable Energy, 35, 2562–2570.
- Ministry of Economic Affairs, 2018. Energy Transition White Paper. Ministry of Economic Affairs, Taipei, Taiwan.
- NREL. 2019. Utility-scale energy technology capacity factors. www.nrel.gov/analysis/tech-cap-factor.html.
- Pekala, L. M., Tan, R. R., Foo, D. C. Y., Jeżowski, J. M. 2010. Optimal energy planning models with carbon footprint constraints. Applied Energy, 87, 1903–1910.
- Rosenthal, R. E. 2018. GAMS – A User’s Guide. GAMS Development Corporation, Washington, DC.
- Taiwan Power Company. 2016. Long-Term Power Development Plan. Taiwan Power Company, Taipei, Taiwan.
- Taiwan Power Company. 2017. Long-Term Load Forecast. Taiwan Power Company, Taipei, Taiwan.
- Taiwan Power Company. 2019. Statistical data. www.taipower.com.tw/tc/page.aspx?mid=43ec1d-29ceck-34db42-ba2e1-4684-9fc8-59881779ac23.
- Tan, R. R., Foo, D. C. Y. 2007. Pinch analysis approach to carbon-constrained sector planning. Energy, 32, 1422–1429.
- Tan, R. R., Ng, D. K. S., Foo, D. C. Y. 2009. Pinch analysis approach to carbon-constrained planning for sustainable power generation. Journal of Cleaner Production, 17, 940–944.

## Index

- **A**
- AHP, see Analytical Hierarchy Process (AHP)
- Algebraic targeting technique, 97
  - cumulative emission load, 24
  - cumulative energy, 24
  - emission load, 24
  - emission load cascade, 24
  - energy cascade, 24
  - feasible cascade, 25, 27
  - infeasible cascade, 25, 27
  - with MS Excel Solver, 28
  - procedure, 25–26
  - structure of, 23–24
- Analytical Hierarchy Process (AHP), 100
- Automated targeting model (ATM)
- carbon capture and storage
  - with LINGO, 46–50
  - with MS Excel Solver, 46
  - with LINGO, 32–34
  - with MS Excel Solver, 31
  - residual emission load, 29
  - residual energy, 29, 30, 33
  - structure of, 29, 30, 33
- UAE
  - carbon-constrained power generation, 111–112
  - water-energy nexus, 115–116

- **B**
- Bioenergy supply chain (BSC)
  - EPPD, 130–131
  - mills and plantations, 122–124, 131
  - Monte Carlo simulation, 126–128, 130–131
  - superstructure optimization, 126–130
- Biomass supply chain network
  - BSCC, 78–79
  - BSPD, 78–79
  - procedure for, 77
  - renewable energy, 76–77
- Biomass supply cumulative curve (BSCC), 78–79, 82–83
- Biomass supply pinch analysis (BSPA), 77
- Biomass supply pitch diagram (BSPD), 78–79, 83
- BSC, see Biomass supply chain (BSC)
- BSCC, see Biomass supply cumulative curve (BSCC)
- BSPA, see Biomass supply pinch analysis (BSPA)
- BSPD, see Biomass supply pinch diagram (BSPD)

- **C**
- Carbon-and-water-constrained energy planning, 115–117
- Carbon capture and storage (CCS), 39–40
  - ATM, 44–50
  - CCPD, 41–43
  - CSPD, 51–53
- Carbon capture system, 41–46, 50, 52, 53, 61–68
  - Carbon capture planning diagram (CCPD), 42
  - compensating power, 41
  - parasitic energy loss ratio, 42
  - retrofit, extent of, 41–42
  - superstructure approach
    - plant level, 64–68
    - sectoral level, 61–64
- Carbon-constrained energy planning (CCEP), 57–60, 109–112
  - carbon intensity of, 5
  - superstructure approach
    - Excel Solver, 59–60
    - superstructure representation, 57–58
  - water footprints, 19
