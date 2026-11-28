# Output 3.3 Plot of the Survivor Function for Myelomatosis Data with Pointwise Confidence Limits

![](bbox=[0.213, 0.182, 0.813, 0.526])

The confidence limits shown in Output 3.3 are pointwise limits, meaning that for each specified survival time, we are 95% confident that the probability of surviving to that time is within those limits. Note that the confidence limits only extend to the largest event time.

Suppose we want confidence bands that can be interpreted by saying that we are 95% confident that the entire survivor function falls within the upper curve and the lower curve. More complex methods are needed to produce such bands, and PROC LIFETEST offers two: the Hall-Wellner method and the equal precision (EP) method. I prefer the EP method because it tends to produce confidence bands that are more stable in the tails. To implement this method, the option becomes PLOTS=S(CB=EP). To get both pointwise and EP bands, use the option PLOTS=S(CL CB=EP), which produces Output 3.4. As is evident in that graph, the confidence bands are always wider than the pointwise confidence limits.