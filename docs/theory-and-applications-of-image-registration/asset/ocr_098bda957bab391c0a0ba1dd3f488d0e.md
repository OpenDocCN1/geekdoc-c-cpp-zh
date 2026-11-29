Table 4.5 Performance measures of Algorithm 4.5 when finding lines in the edge images in Fig. 4.2 using parameters n_min = 50 pixels and dr = 2 pixels.

| Figure 4.7 | TME | TPR | FPR | ADE | APE | ALL |
|---|---|---|---|---|---|---|
| (a) | 0.11 | 1.00 | 0.61 | 0.50 | 1.12 | 279 |
| (b) | 0.25 | 0.88 | 0.64 | 1.00 | 1.13 | 235 |
| (c) | 0.41 | 0.88 | 0.67 | 1.02 | 1.13 | 235 |
| (d) | 0.53 | 0.81 | 0.63 | 1.05 | 1.14 | 253 |
| (e) | 1.00 | 0.75 | 0.58 | 1.10 | 0.97 | 269 |
| (f) | 1.14 | 0.75 | 0.50 | 1.12 | 0.95 | 268 |

TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; ALL, average line length; and TME, computation time.

The contour tracing method does not require intensity or gradient information at the edges. It starts from an edge image and approximates each edge contour by a sequence of line segments with a required error tolerance. The method has the disadvantage of requiring edge contours that can be traced. If the provided edges are disconnected or adjacency relation between the points is not available, this algorithm cannot be used to detect the lines.

The computational complexity of Algorithm 4.5 depends on the number of provided edge pixels. It also depends on the number of detected lines. As n_min or dr is increased, fewer line segments are detected, requiring fewer least-squares estimation. Therefore, the computational complexity of Algorithm 4.5 is a linear function of the number of edges and the number of detected lines.

Natural images contain radiometric and digital noise. Radiometric noise, which is primarily sensor noise, can be reduced by smoothing the image in the spatial or temporal domain. Digital noise is caused by the discrete nature of pixel coordinates, displacing projected scene points by up to half a pixel. When a straight edge in the scene appears horizontal, vertical, or diagonal, it creates a straight line; however, when a straight edge in the scene projects to a line in the image plane that has an orientation other than a multiple of 45°, it breaks into a combination of line segments. Such digital errors contribute to the positional and directional accuracies of detected lines.

To reduce digital noise in an edge contour, the digital domain of the edge contour is taken to a continuous one, replacing each edge contour by a smooth and continuous curve. Similar to image smoothing that is done to reduce radiometric noise, curve fitting is done to reduce digital noise. Next, a line detector is described that replaces an edge contour by a smooth curve and identifies straight segments within the curve.