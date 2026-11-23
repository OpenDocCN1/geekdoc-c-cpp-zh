

## TABLE 1.1
Planetary Boundaries as Proposed by Rockström et al. (2009)

| Earth System Process | Parameters | Proposed Boundary | 2009 Level | Pre-Industrial Level |
| :--- | :--- | :--- | :--- | :--- |
| Climate change | CO2 concentration (ppm) | 350 | 387 | 280 |
| | Change in radiative forcing (W/m²) | 1 | 1.5 | 0 |
| Biodiversity loss | Extinction rate (10⁻⁶/year) | 10 | >100 | 0.1–1 |
| Nitrogen cycle | Net reactive N use by humans (Mt/yr) | 35 | 121 | 0 |
| Phosphorus cycle | Net P flow into sea (Mt/yr) | 11 | 8.5–9.5 | ~1 |
| Stratospheric ozone depletion | Concentration of ozone (Dobson unit) | 276 | 283 | 290 |
| Ocean acidification | Mean saturation state of aragonite in surface seawater | 2.75 | 2.90 | 3.44 |
| Freshwater use | Water consumption (km³/yr) | 4,000 | 2,600 | 415 |
| Land use change | Land cover converted to crop land (%) | 15 | 11.7 | Low |
| Atmospheric aerosol loading | Particulate concentration in the atmosphere | | Not specified | |
| Chemical pollution | Quantity of various pollutants discharged into different compartments | | Not specified | |

In addition to the intent by nations, organizations, and individual persons to shift to climate-friendly behavior, technological enablers are essential. Some key technologies are discussed in the next section.

## 1.2 Technological Decarbonization Solutions

CO2 accounts for a disproportionate share of radiative forcing when compared with other GHGs. Thus, many climate change mitigation measures focus specifically on reduction of CO2 emissions, much of which is the result of the combustion of fossil fuels (coal, petroleum, and natural gas – NG). Measures to reduce carbon intensity of energy systems include the following:

- Shifting to lower-carbon fossil fuels (e.g., from coal to NG)
- Shifting to nuclear energy
- Shifting to renewable energy (e.g., solar, wind, hydroelectric, or biomass)
- Supply-side energy efficiency enhancement
- Demand-side energy conservation and efficiency enhancement
- CO2 capture, utilization, and storage (CCUS)
- CO2 removal (CDR) or negative emissions technologies (NETs)

![](img/8adab9bc7be9df1b08268a6fdda6ef51_22_0.png)

FIGURE 1.1 Technology wedges to reduce global GHG emissions.

The list above is by no means exhaustive, but it represents some of the most important technologies being considered. These techniques, and others not listed, may be deployed at scale as “technology wedges” (Figure 1.1; adapted from Pacala and Socolow, 2004) to contribute incrementally towards a global target for GHG emissions cuts; such an approach is more plausible than the assumption of a single technological solution. Since it has been estimated that deep cuts resulting in net zero emissions will be needed to achieve a climate trajectory of acceptable risk level (IPCC, 2018), it follows that CDR/NETs will be needed on a large scale to remove CO2 from the atmosphere, and thus offset emissions generated elsewhere (Haszeldine et al., 2018). Given the availability of many of these decarbonization technologies at present, or in the near future, decision makers will inevitably need to determine which measures to implement for specific locations and time frames. Such decisions will need to take into account various constraints such as economics, space, pollution levels, and social acceptability, among others. Decision support techniques will thus be essential to ensure that the best technologies are selected for implementation for any given context. The next section introduces one specific family of decision support tools.

## 1.3 Process Integration and Climate Change

Process integration emerged as a branch of chemical engineering in the 1970s to address efficiency concerns in energy-intensive process plants through optimal design of heat recovery system. Interest was driven largely by the global escalation of oil price and energy costs as a result of instability in the Middle East. At the time, alternative approaches based on pinch analysis and mathematical programming were developed as competing schools of thought. Pinch analysis is a two-stage, insight-based approach based on thermodynamic principles. Graphical displays are extensively used to determine system-level energy budgets (known in the process integration literature as targets) and to determine surplus and deficit zones in a given set of process units. Such information can then be used for subsequent design of heat exchanger networks (HENs) that achieve the predetermined targets. On the other hand, mathematical programming relies on representation of system components (e.g. heat exchangers, hot and cold streams, etc) via algebraic equations and inequalities. Once a suitable performance measure, or objective function, is defined, a mathematical programming model can then be solved to optimality through the application of an appropriate algorithm.

Pinch analysis and mathematical programming approaches have their respective advantages and drawbacks. Pinch analysis methods require significant simplifying assumptions prior to use, and they may thus not be well-suited to dealing with detailed nuances of specific cases. On the other hand, they are inherently insight-based and are able to provide effective decision support by clearly indicating to the decision maker not only what the solution is but also why the solution is as it is. By comparison, mathematical programming models can be more readily customized to reflect various unique problem details. They are, however, also less transparent to the user. While a properly coded mathematical programming can, in principle, be relied upon to give a reliable solution, any errors in the model-building process are much harder to detect in the output solution. An important trend that has been observed in the evolution of process integration as an area of research is the increased appreciation of the complementary – rather than competing – roles that pinch analysis and mathematical programming can play as problem-solving strategies (Klemeš and Kravanja, 2013).

While process integration originally focused on heat integration problems for enhancing energy efficiency in process plants (Linnhoff et al., 1982), various extensions of this framework have been proposed. For example, the analogy between heat transfer and mass transfer led to the emergence of mass integration for the efficient use of industrial mass separating agents such as solvents (El-Halwagi and Manousiouthakis, 1989). The diversity of process integration applications is documented in a comprehensive handbook with contributions from many of the field’s most authoritative figures (Klemeš, 2013). A recent review focuses on pinch analysis developments (Klemeš et al., 2018).

Dhole and Linnhoff (1993) first proposed the potential of process integration as a means of reducing emissions of industrial sites. The emissions cuts they describe are the direct result of reduced fuel consumption due to increased heat recovery and improved efficiency. Significantly, their work predated the broader public understanding of climate change that occurred in the late 1990s and early 2000s. In the 21st century, Tan and Foo (2007) proposed process integration as a tool to facilitate decarbonization via the carbon emissions pinch analysis (CEPA) technique. In their seminal work (Tan and Foo, 2007), a graphical pinch CEPA approach was proposed for the optimal matching of energy sources and demands, taking into account carbon intensity constraints. An equivalent linear programming (LP) model was also described. The method was applied to a simplified problem involving allocation of primary energy sources at the level of an entire country. Since its inception, the general CEPA methodology has been extended and adapted to different problem variants and geographical contexts, many of which are described in a review paper (Foo and Tan, 2016). The extension of CEPA to different measures of energy quality, such as land and water footprint, is described in a unified manner in a handbook chapter (Tan and Foo, 2013), while a reader-friendly introductory tutorial is given in an encyclopedia chapter (Tan and Foo, 2007). More recently, Tan and Foo (2018) proposed the term carbon management networks (CMNs) to collectively describe the application of process integration to the problem of climate change mitigation. They discussed briefly about the steady growth of specialist CEPA literature as a branch of process integration.1 International interest in CEPA has been demonstrated by applications in different countries across six continents, including Ireland (Crilly and Zhelev, 2010), the United States of America (Walmsley et al., 2015), Brazil (de Lira Quaresma et al., 2018), Nigeria (Salman et al., 2018), the Baltic States of Estonia, Latvia, and Lithuania (Balezentis et al., 2019), as well as the countries represented in the chapters comprising the second half of this book. An international expert workshop was hosted by International Energy Agency (IEA) in year 2017 to examine the role of process integration and CEPA on GHG mitigation. An international expert workshop was hosted by International Energy Agency (IEA) in year 2017 to examine the role of process integration and CEPA on GHG mitigation. A recent article also examines the potential role of CEPA from a policy development standpoint (Andiappan et al., 2019). The rest of this book is intended to give a more detailed and accessible tutorial treatment of this area of study for the non-specialist reader. There are also five contributed chapters of case studies for China, New Zealand, India, the United Arab Emirates (UAE), Malaysia, and Taiwan, using CEPA and its extensions.

## References

Andiappan, V., Foo, D. C. Y., Tan, R. R. 2019. Process-to-Policy (P2Pol): Using carbon emission pinch analysis (CEPA) tools for policy-making in the energy sector. Clean Technologies and Environmental Policy, 21, 1383–1388.

1 As of end of 2019, the original CEPA paper (Tan and Foo, 2017) has been cited more than 200 times in the Scopus database.

