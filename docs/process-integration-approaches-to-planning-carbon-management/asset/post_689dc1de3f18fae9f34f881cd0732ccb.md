
the near future to have the largest population in the world. Chapter 8 by Lim and Tarun, on the other hand, discusses the use of ATM in the United Arab Emirates (UAE), a relatively small country but one with very high per capita carbon emissions. In addition, due to its arid climate, the water and energy issue in UAE is particularly pronounced. Then, in Chapter 9, Andiappan, Ng, and Foo illustrate the combination use of CEPA and superstructural model at the supply chain level in Malaysia. This work shows the potential for use of abundant biomass resources from agro-industrial systems as a low-carbon energy source. Finally, Chapter 10 by Lee describes carbon-constrained energy planning in Taiwan, an industrialized but small and resource-constrained island. Unlike the previous four chapters, Lee makes use of a mathematical programming approach. Although these chapters were written to be stand-alone contributions, the reader may easily cross reference any unclear concepts with the CEPA tutorials in the first half of the book. Supplementary files such as spreadsheet and mathematical models are also available in the book’s supporting website (www.crcpress.com/9780815390923) for the ease of use for readers (please look for logo in the book).

The ten chapters of this book provide an entry point for any reader to explore CEPA and CMN, which represents our modest scientific contribution to the looming problem of climate change.

Dominic C. Y. Foo and Raymond R. Tan
January 2020

LINGO® is a registered trademark of Lindo Systems, Inc. for Product Information, please contact:

Lindo Systems
1415 North Dayton Street
Chicago, IL, 60642 USA
Tel: (800) 441-BEST(2378), (312)988-7422, Support: (312)988-9421
Fax: (312)988-9065
E-mail: info@lindo.com
Web: www.lindo.com

![](img/8adab9bc7be9df1b08268a6fdda6ef51_14_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Authors

![](img/8adab9bc7be9df1b08268a6fdda6ef51_15_0.png)

Dominic C. Y. Foo is a professor of process design and integration at the University of Nottingham Malaysia. He is a fellow of the Institution of Chemical Engineers, a fellow of the Academy of Science Malaysia, a chartered engineer with the UK Engineering Council, and a professional engineer with the Board of Engineers Malaysia. He works on process integration for resource conservation and CO2 reduction, with more than 400 published works. Prof. Foo is the co-editor-in-chief for Process Integration and Optimization for Sustainability, subject editor for Process Safety & Environmental Protection, and an editorial board member for several other renowned journals.

Environmental Protection,

![](img/8adab9bc7be9df1b08268a6fdda6ef51_15_1.png)

Raymond R. Tan is a professor of chemical engineering and university fellow at De La Salle University, Philippines. He is also a member of the National Academy of Science and Technology of the Philippines. His main areas of research are process systems engineering and process integration, where he has over 300 published works. Prof. Tan received his BS and MS degrees in chemical engineering and PhD in mechanical engineering from De La Salle University. He is also co-editor-in-chief of Process Integration and Optimization for Sustainability, subject editor of Sustainable Production and Consumption, and an editorial board member of Clean Technologies and Environmental Policy.

![](img/8adab9bc7be9df1b08268a6fdda6ef51_16_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Part A

## Basic Methodology for Carbon Management Networks

![](img/8adab9bc7be9df1b08268a6fdda6ef51_18_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 1

## Global Energy and Climate Landscape

### 1.1 Introduction

There is a strong global scientific consensus that emissions of greenhouse gases (GHGs), such as carbon dioxide (CO2), methane (CH4), and nitrous oxide (N2O), from human activities are driving climate change (IPCC, 2018). Atmospheric concentration of CO2 now exceeds 400 ppm, which is well above the levels that prevailed in pre-industrial times. Emission levels have also been steadily increasing due to economic and demographic trends. Population growth coupled with raising standards of living have led to increased emissions resulting from fossil energy use for provision of electricity, industrial goods, and transportation services, while shifts in dietary preferences have also led to increased GHG emissions from agriculture. Business-as-usual (BAU) GHG emissions trends are expected to cause disruptive changes in the Earth’s climatic system, with mean atmospheric temperature rising by more than 2°C by the end of the century. On the other hand, sufficiently deep cuts in global GHG emissions can limit temperature rise to a relatively safe and manageable level of 1.5°C. However, due to the complex dynamics of atmospheric carbon and energy balances, the effects of emissions reductions are also highly time-dependent. Dramatic reductions will need to be implemented in the short and medium terms, so as to reduce net CO2 emissions to zero by approximately mid-century (IPCC, 2018). However, even if such deep cuts are achieved, the radiative forcing of carbon stock already in the atmosphere will continue to cause mean temperature to rise in subsequent decades.

There are numerous potential adverse risks that can result even from a seemingly modest increase in mean temperature in the range of 1.5°C-2°C (IPCC, 2018). For example, sea level is expected to rise through expansion of seawater and melting of polar ice in the Arctic and Antarctic. Such sea level changes can then result in potential displacement of people from many densely populated, low-lying coastal cities and communities. Furthermore, actual temperature changes in specific geographical locales can deviate from the global mean level. Significant risks can result from the complexity of climate and weather systems, causing temperature deviations away from historical levels to which inhabitants are accustomed. Temperature anomalies may thus be positive (e.g., heat waves) or, counterintuitively, negative (e.g., abnormally cold conditions). Other risks pertain to changes in precipitation patterns, which can have major implications on major population centers that rely on rain to sustain water supply for agriculture, domestic use, electricity generation, and other economic activities. Increased thermal energy in warmer seas can also result in increased frequency of extreme weather events, thus leading to more powerful hurricanes and typhoons. Finally, positive feedback loops can cause further acceleration of global warming. For instance, melting of highly reflective polar ice can result in increased albedo (radiation absorption) by exposed ocean surface, further accelerating heating near the North Pole.

Potential risks from climate change stem from interactions with other critical sustainability issues, such as those listed by Rockström et al. (2009). As previously mentioned, climatic disruptions can lead to water stress if changes in seasonal precipitation levels lead to drought. Changes in ambient temperature can also lead to shifts in land use patterns. For example, it is entirely conceivable that entire agricultural regions in many countries will be rendered unsuitable to grow traditional, culturally accepted crops in future decades, as a result of changes in moisture and temperature levels. In such cases, adaptation measures such as shifting to alternative crops will be needed. Mass migration of human communities may become necessary as a result of such localized changes in weather, or from coastal inundation. Temperature shifts can also affect biodiversity of terrestrial and marine ecosystems. Effects on marine life and fauna will also be compounded by ocean acidification resulting from higher levels of CO2. Such damage can put even greater pressure on what are considered as safe planetary boundaries (Rockström et al., 2009). Table 1.1 lists the proposed planetary boundaries in comparison with prevailing values at the time; note that in the case of atmospheric CO2, concentration, there has already been a significant increase in the years following the publication of their work.

There has been significant international concern about climate change since the late 20th century. In 2015, the 21st Conference of Parties (COP 21) of the United Nations Framework Convention on Climate Change (UNFCCC) led to the Paris Agreement, which seeks to limit mean temperature rise to well below the high risk level of 2°C, through voluntary Nationally Determined Contributions (NDCs) committed by parties. This agreement represents significant progress from the earlier Copenhagen Agreement from COP 15 in 2009 and the Kyoto Protocol in 1997 (Held and Roger, 2018). Nevertheless, significant geopolitical barriers remain, as illustrated by the withdrawal of the United States from the Paris Agreement in 2017. Such decisions illustrate how narrow political interests might derail global efforts to curb climate change, despite a broad consensus on the need for action among most countries.
