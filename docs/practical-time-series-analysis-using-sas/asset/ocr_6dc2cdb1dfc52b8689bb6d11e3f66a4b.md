# Figure 8.5 Irregular component for US e-commerce

![](bbox=[0.146, 0.11, 0.878, 0.535])

This series is revisited in Section 9.2, where more advanced analyses than simple seasonal adjustments included in PROC X12 are applied. Moreover, the possibilities for extracting unobserved components using PROC UCM are applied to the series of e-commerce in Chapter 12.

# 8.4 Seasonal Adjustment of UK Unemployment

In this section, the time series of the monthly numbers of unemployed in the UK for the period January 1955 to February 2011 is seasonally adjusted, using only the simplest original techniques offered by X11. The main point of this example is to demonstrate the flexibility and generality of the method. The series is very long with many shifting levels, including shifts in the seasonal component.

The series is pictured in Figure 8.6 for the entire span of years. This monthly time series hardly shows a seasonal pattern, unlike the more detailed plot of the data for just a few years, even if high values in the winter months are expected due to higher unemployment caused by the weather. (See Figure 8.7.) A plausible explanation for the seemingly non-seasonal behavior might be that the underlying changes in the level of unemployment due to the shifting economic conditions dominate the seasonal component. The adjustment procedure in this section, however, gives another picture. The seasonal component clearly has a huge impact.