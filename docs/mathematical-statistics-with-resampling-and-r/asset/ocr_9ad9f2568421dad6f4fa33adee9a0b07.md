![](bbox=[0.31, 0.09, 0.72, 0.35])

# FIGURE 9.12 Residuals plot for the Spruce data, with a smoothing plot smooth indicating slight curvature.

Figure 9.7. Figure 9.12 shows another procedure, a smoothing spline, a mathematical analog of the old-time draftsman's device—a "spline" was a thin piece of wood that was bent as needed for tracing smooth curves. Calculating these is beyond the scope of this book, but most statistical software offers options to create these smoothers.

The smoother added to the residuals plot (Figure 9.12) indicates slight curvature that should lead the researcher to some more investigation. Indeed, for these data (refer to the description on page 8), the observations do not come from one population since the seedlings were planted under different conditions.

```
Spruce regression example, continued from page 257.
The resid command gives the residuals for a regression.

plot(SpruceHt_change, resid(spruce.lm), ylab = "*Residuals*")
abline(h=0)
lines(smooth.spline(SpruceHt_change, resid(spruce.lm), df = 3),
col="blue")
```

# Example 9.6 Here are sugar and fat content (in grams per half cup serving) for a random sample of 20 brands of vanilla ice cream.

| Sugar | 15 | 13 | 20 | 23 | 11 | 21.5 | 12 | 23 | 23.0 | 19 |
|---|---|---|---|---|---|---|---|---|---|---|
| Fat | 8 | 8 | 16 | 14 | 7 | 15.5 | 8 | 21 | 15.5 | 16 |
| Sugar | 19.0 | 19 | 21.8 | 17 | 20 | 17 | 20 | 16 | 11 | 12 |
| Fat | 4.5 | 13 | 13.5 | 12 | 16 | 8 | 15 | 8 | 7 | 6 |