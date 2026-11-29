![](bbox=[0.133, 0.117, 0.9, 0.472])

Figure 4.6 (a)-(f) Lines detected in the edge images in Fig. 4.2 by Algorithm 4.4 when using gradient directions and gradient magnitudes at the edges computed in the corresponding intensity images in Fig. 4.1. The parameters of the algorithm used to find these are n_min = 50 pixels, d_P = 2 pixels, and dθ = 2°. Correctly detected lines are shown in green, while incorrectly detected lines are shown in red.

Table 4.4 Performance measures of Algorithm 4.4 when using the edge images in Fig. 4.2 and the gradient directions and gradient magnitudes computed from the intensity images in Fig. 4.1 and letting d_P = 2 pixels, dθ = 2°, and n_min = 50 pixels.

| Figure 4.6 | TME | TPR | FPR | ADE | APE | ALL |
|---|---|---|---|---|---|---|
| (a) | 0.14 | 0.88 | 0.70 | 0.28 | 0.94 | 232 |
| (b) | 0.16 | 0.75 | 0.74 | 0.29 | 0.89 | 193 |
| (c) | 0.15 | 0.94 | 0.77 | 0.53 | 1.01 | 162 |
| (d) | 0.16 | 0.88 | 0.75 | 0.93 | 1.06 | 123 |
| (e) | 0.20 | 0.75 | 0.80 | 1.07 | 0.87 | 128 |
| (f) | 0.20 | 0.75 | 0.76 | 1.14 | 1.04 | 117 |

TME, computation time in seconds; TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; and ALL, average line length.