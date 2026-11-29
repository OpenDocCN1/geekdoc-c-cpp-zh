![](bbox=[0.08, 0.07, 0.92, 0.36])

Figure 7.18 Similar to Fig. 7.15 but using 150 homologous points in the images.

Table 7.1 Registration root-mean-squared error (RMSE) in pixels measured at grid points when registering the image sets in Fig. 7.15 using surface spline (SS), piecewise linear (PWL), moving least squares (MLS), and weighted linear (WL) transformations. Results on noisy homologous points are signified by "Noisy" in the leftmost column. The computation times are in seconds shown under "TME."

| Number of points | SS RMSE | SS TME | PWL RMSE | PWL TME | MLS RMSE | MLS TME | WL RMSE | WL TME |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 20 | 1.31 | 0.50 | 0.93 | 0.84 | 1.51 | 1.81 | 1.48 | 0.62 |
| 20 Noisy | 4.02 | 0.49 | 1.99 | 0.83 | 2.84 | 1.23 | 2.63 | 0.61 |
| 50 | 0.71 | 1.11 | 0.60 | 2.06 | 1.16 | 2.36 | 1.26 | 1.52 |
| 50 Noisy | 2.65 | 1.18 | 1.99 | 2.06 | 1.99 | 2.30 | 1.98 | 1.52 |
| 150 | 0.48 | 4.41 | 0.36 | 6.67 | 0.95 | 9.68 | 1.13 | 4.51 |
| 150 Noisy | 2.68 | 4.56 | 2.10 | 6.68 | 1.62 | 7.38 | 1.60 | 4.50 |

# ### 7.4.6 Choosing the Right Transformation Model

If some information about the geometries of the images to be registered is available, a suitable transformation model to register the images can be chosen. Some transformation models adapt better than others to local geometric differences between the images. If no information about the geometries of the images to be registered is available, an adaptive transformation should be used to register the images. PWL, MLS, and WL are locally adaptive transformation models. Although SS can also represent nonlinear geometric difference