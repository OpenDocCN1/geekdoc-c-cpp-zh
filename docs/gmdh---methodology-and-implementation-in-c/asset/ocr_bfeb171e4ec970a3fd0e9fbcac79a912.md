| # | x1 | x2 | x3 | x4 | x5 | x6 | y |
|---|---|---|---|---|---|---|---|
| 45 | 36 | 2 | 3.5 | 131 | 37.92 | 0.172 | 25.2 |
| 46 | 36 | 2 | 1.5 | 100 | 32.16 | 0.00025 | 7.8 |
| 47 | 36 | 2 | 2 | 100 | 39.12 | 0.000238 | 12 |
| 48 | 36 | 4 | 2.5 | 100 | 38.08 | 0.00006 | 5.8 |
| 49 | 36 | 4 | 3 | 100 | 42.44 | 0.000148 | 8.4 |
| 50 | 36 | 4 | 3.5 | 100 | 43.56 | 0.005514 | 9.2 |

At the second iteration (level) of the GMDH network, the minimum value of the checking error is EPI = 0.151. This value corresponds to neuron 6, showing that neuron 6 is the best. The best neurons are in the order of 6, 4, 1, 7, 2 and 3, with the overall best neuron being 6. This overall best neuron must be connected to neurons 10 and 6 of the first (previous) level. The 6 coefficients are given in tree[2][1][i] corresponding to the 6 coefficients used for the Ivakhnenko polynomial. Therefore, it is seen that the information encoded in d[k; k = 1, ..., p = m(m - 1)/2, tree[l][j][i]; l = 1, ..., level; j = 1, ..., m; i = 1, ..., 6] it is possible to grow the GMDH network with all node connections from level (layer) to level, and also obtain the model relating the optimal output neuron to intermediate neuron connections and input variables. The network information can be summarized as:

+   - $(x_{i,3}, x_{i,4}) \leftarrow 10 \quad (u_{i,10}, u_{i,6}) \leftarrow 6$
+   - $(x_{i,2}, x_{i,3}) \leftarrow 6 \quad (u_{i,4}, u_{i,13}) \leftarrow 4$
+   - $(x_{i,4}, x_{i,5}) \leftarrow 13 \quad (u_{i,1}, u_{i,7}) \leftarrow 1$
+   - $(x_{i,2}, x_{i,4}) \leftarrow 7 \quad (u_{i,10}, u_{i,8}) \leftarrow 7$
+   - $(x_{i,2}, x_{i,5}) \leftarrow 8 \quad (u_{i,4}, u_{i,12}) \leftarrow 2$
+   - $(x_{i,3}, x_{i,6}) \leftarrow 12 \quad (u_{i,6}, u_{i,12}) \leftarrow 3$

Therefore, the equations that define the models for the checking data set are given as follows:

\( u = -0.5519311 - 14.9265x_3 + 0.13005x_4 - 904898x_3^2 - 0.00157262x_2^2 + 0.202222x_3x_4. \)
\( v = -0.842936 - 10.5842x_2 + 17.7297x_3 + 1.97805x_2^2 - 1.03626x_3^2 - 2.34478x_2x_3. \)