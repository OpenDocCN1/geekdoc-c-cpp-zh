```
scale_y_continuous(limits=c(0, 45)) +\nscale_x_continuous(limits=c(0, 60)) +\ngeom_text(aes(label = label), data = label, vjust = "top",\nhjust = "right", size=6)\nlabs(title="Correlation Between Employment Deprivation and Psychiatric Prescriptions", x="Percentage of Employment Deprivation",\ny="Percentage of Psychiatric Prescriptions")
```

![](bbox=[0.2, 0.25, 0.9, 0.6])

The scatterplot shows a blue line cutting through the data points and indicating a positive correlation. Our text appears in the bottom right of the scatterplot, ending at (50, 15). Overall, the scatterplot demonstrates there is a positive and strong correlation between the percentage of employment deprivation and the percentage of psychiatric prescriptions in Scottish datazones.

Apart from plotting the relationship, we can also calculate R²:

```
.08 * .808\n[1] 0.652864
```

This tells us that 65.3% (0.653 x 100) of the variance in the psychiatric prescriptions percentage is explained by the percentage of employment deprivation in Scottish datazones.

Now, let's flip the two variables and see if we get different answers.

```
cor(simd::pct_employment_deprived, simd::pct_depress, use="complete.obs")\n[1] 0.8079166
```