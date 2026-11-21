![](bbox=[0.16, 0.09, 0.84, 0.65])

Figure 6.3 Constrained Substitute (first-order meta-algorithmic pattern). The schematic for the correlation or "training" phase is shown at the top, and the scheme for the run-time or "deployment" phase is shown at the bottom

In the correlation phase, we determine whether a PG can be used as a substitute for the original FG. The PGs and the FGs are executed against a set of ground truth samples. The output from the application of the PG and the FG is then used to statistically obtain the following correlations:

+   1. C(p,f) correlation between the results of the FGs and PGs
+   2. C(f,GT) the correlation between the results of the full algorithm and the ground truth data
+   3. C(p,GT) the correlation between the results of the partial algorithm and the ground truth data