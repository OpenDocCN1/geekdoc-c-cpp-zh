```
shape=urban, colour=factor_quintile), position="jitter") +
labs(x="Percentage Employment Deprived",
y="Percentage Prescribed Psychiatric Medication",
title="Psychiatric Prescriptions by Employment Deprived",
subtitle="By Community Type and Deprivation",
shape="Community Type", colour="Deprivation") +
scale_colour_brewer(palette="Spectral")
```

# Percentage Psychiatric Prescriptions by Percentage Employment Deprived by Community Type and Deprivation

![](bbox=[0.13, 0.3, 0.65, 0.56])

# CONCLUSION

Understanding how to visually present data is a critical skill in today's world. There are a great many ways one can go about visualising data, some more successful than others. In this chapter, we looked at four common ways of presenting data—bar plots, histograms, box plots, and scatterplots – and examined options for altering the base plot. We have only touched on techniques and options for visualising data, and I strongly recommend looking on Wickham's books (Wickham, 2009; Wickham and Grolemund, 2017), the ggplot2 website, and other online R forums for additional information.

# R PACKAGES USED IN THIS CHAPTER

+   * car
+   * foreign
+   * ggplot2
+   * gridExtra
+   * plyr