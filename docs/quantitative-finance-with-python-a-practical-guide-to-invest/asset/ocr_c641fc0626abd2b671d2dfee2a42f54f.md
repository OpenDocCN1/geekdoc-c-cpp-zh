instantaneous forward rates, and find that it peaks prior to the end of the curve, which corresponds to the point at which the slope of the increase in the traded swap rates begins to level off. One reason that yield curves tend to increase more slowly at longer maturities is the inherent convexity in longer maturity securities. This convexity is a desirable feature, meaning investors may demand lower yields to gain exposure to it. As such, it is possible that this is one reason that we observe this phenomenon in the extracted forward rates.

# ## 13.5.7 Empirical Observations of the Yield Curve

Although the yield curve is a highly dimensioned object with many interconnected, correlated segments, there is some commonality in the movements that we tend to observe. In fact, a PCA analysis9 shows that the vast majority of the movements in interest rate curves can be explained by the first few principal components. As a result, when necessary we can reduce the dimensionality of our problem significantly and work with a handful of underlying principal components.

Empirical analysis also tends to show that most of the movements in the yield curve are characterized by changes in the level of rates, changes in the slope of the curve and changes in its curvature/convexity. Consequently, when modeling a yield curve we must ensure we make realistic assumptions about how the level, slope and curvature can evolve over time. The slope of the curve is of particular interest to market participants as they look for clues regarding expected future Fed policy decisions.

In economic terms, the yield curve can be decomposed into a few main drivers:

+   - Fed Policy Rate(s): Short term rate set by the Fed aimed at managing economic growth and inflation.
+   - Inflation: (Nominal) Bonds lose value in the presence of inflation and thus investors will require higher levels of interest when inflation is higher.
+   - Term Premia: Premium investors are compensated for locking up their capital for longer periods.
+   - Policy Uncertainty: Expected future Fed policy decisions and uncertainty around these decisions

Of particular interest is the term premium as this helps develop an appreciation for the fair slope of the yield curve. This is directly relevant to the Fed as well as other market participants. Multiple models of the empirical dynamics of the term premia have been created, such as the Adrian-Crump-Moench term premia model [187]

# ## 13.5.8 Fed Policy and the Yield Curve

The Federal reserve plays a large role in the shape of the yield curve as well as its movements over time. Notably, the Fed is responsible for setting short term interest