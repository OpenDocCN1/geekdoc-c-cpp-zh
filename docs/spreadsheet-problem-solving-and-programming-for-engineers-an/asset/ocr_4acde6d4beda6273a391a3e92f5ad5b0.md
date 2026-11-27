Making claims based on data is an important activity for engineers and scientists. We introduce several, common hypothesis tests for this purpose, contrasting again built-in functions with Data Analysis tools. Following this, we move on to fitting models to data with regression analysis. Here, we include the use of the Trendline tool and point out its limitations. Again, there is a comparison with on-sheet live calculations using built-in functions, including the vector-matrix collection, and the Data Analysis Regression tool. Finally, we introduce how to build models with stepwise regression and assessing model adequacy.

To use the Data Analysis tools, you have to activate the Analysis Toolpak as an add-in. This is accomplished with the Add-Ins dialog box, which is available via File ➜ Options ➜ Add-ins ➜ Go... or the shortcut Alt+T+I. In the Add-ins dialog box, you should ensure that the Analysis Toolpak is checked, then click OK. Since we will use the Analysis Toolpak - VBA add-in later, you might as well activate that too.

To confirm the activation of the Analysis Toolpak, you can check the Analyze group on the Data tab of the Ribbon and see the Data Analysis listed.

# 8.1 DESCRIPTIVE STATISTICS

At the heart of statistics are the concepts of the population and a sample, which are illustrated in Figure 8.1. The population may be finite or infinite. A finite population has a countable number of members, such as a census, whereas, an infinite population is typically a continuous property, such as temperature or pressure. Practical observations can convert an infinite population into a finite one. For example, if we are measuring temperature over a range from 0°C to 100°C with an instrument with a resolution of 0.1°C, there would only be 1,000 possible values. This is therefore finite. However, if the number of values is large, it will be a good approximation to an infinite population.

A statistical sample is a set of individual observations from within a population to estimate characteristics of the entire population. The number of items in

![](bbox=[0.19, 0.72, 0.8, 0.89])

FIGURE 8.1 The population and a sample data set obtained through observation.