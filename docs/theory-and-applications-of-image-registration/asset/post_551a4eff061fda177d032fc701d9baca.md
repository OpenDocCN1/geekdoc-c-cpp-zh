
![](img/0903b744ebe6a3b6d2870cd9c53b3abc_117_0.png)

Figure 4.11 (a)–(f) Lines detected in the images in Fig. 4.1 by Algorithm 4.7 when letting σ_g = 50 pixels, σ_l = 1, dθ = 3°, and σ = 3 pixels. Correctly detected lines are shown in green, while incorrectly detected lines are shown in red.

in a region by weighted least squares, the weights are gradient magnitudes at the pixels, and finding the intersection of that plane with another plane that represents the average intensity of pixels in the region.

The lines detected by Algorithm 4.7 when using the images in Fig. 4.1 and letting σ_g = 1, σ = 3.0 pixels, and dθ = 3° are shown in Fig. 4.11. These parameters were determined interactively to produce overall highest TPR. Digital noise in the calculation of gradient direction can sometimes result in two regions with slightly different gradient directions at the two sides of an edge. An example is shown in Fig. 4.11a. Two very close lines (shown in red and green) are detected at approximately 225° angle, one of which is redundant.

The performance measures of Algorithm 4.7 for the lines detected in Fig. 4.11 are summarized in Table 4.7. Although this algorithm is one of the fastest tested, its TPR measures are slightly better than those of the clustering-based Algorithm 4.4 and Hough transform Algorithm 4.1 when noise is low, but it is worse than all other algorithms when noise is high. Its FPR measures are better than those of clustering-based Algorithm 4.4 and edge tracing and subdivision-based Algorithm 4.5, but they are worse than those of all other algorithms. Obtained line lengths are better than those of Algorithm 4.4, but are worse than those of all other algorithms.

Table 4.7 Performance measures of Algorithm 4.7 when using images (a)-(f) in Fig. 4.1 and letting n_min = 50 pixels, g_l = 1, dθ = 3°, and σ = 3 pixels.

| Figure 4.11 | TME | TPR | FPR | ADE | APE | ALL |
|---|---|---|---|---|---|---|
| (a) | 0.22 | 1.0 | 0.41 | 0.80 | 1.63 | 285 |
| (b) | 0.19 | 0.94 | 0.35 | 1.16 | 1.55 | 269 |
| (c) | 0.17 | 0.94 | 0.40 | 0.85 | 2.05 | 205 |
| (d) | 0.15 | 0.75 | 0.43 | 1.14 | 1.88 | 160 |
| (e) | 0.15 | 0.50 | 0.56 | 0.82 | 2.17 | 148 |
| (f) | 0.32 | 0.44 | 0.50 | 0.73 | 1.56 | 131 |

TME, computation time in seconds; TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; and ALL, average line length.

Determining the best parameters of a line detector can be a difficult task. von Gioi et al. [24–26], using the segment validation method of Desolneux [27], developed a method for finding the best parameters of the line detection method of Burns et al. [23] by minimizing the number of false detections. They also reduced the effect of digital noise by reducing the scale of the image slightly (by 80%). In addition, they ordered pixels in a region according to their gradient magnitudes and formed a line starting from the highest gradient pixel and gradually using lower gradient pixels until a well-defined line was obtained. Implementation of this refined region subdivision method is referred to as Algorithm 4.8 in the following discussions.

All results reported for Algorithm 4.8 are obtained from the software made publicly available by von Gioi et al. [28]. Results reported on Algorithms 4.1–4.7 are those obtained from software developed by closely following the steps in the respective algorithms described in the preceding sections.

Lines detected in the images in Fig. 4.1 by Algorithm 4.8 are shown in Fig. 4.12 and the obtained performance measures are summarized in Table 4.8. This algorithm produces very good results when the images contain either no noise or very little noise. The best results are obtained for images (a) and (b) when compared with the results of most algorithms; however, at higher noise levels, the performance measures of the algorithm fall quickly, becoming worse than the performance measures of Algorithm 4.7.

Computational complexities of Algorithms 4.7 and 4.8 are both a linear function of the number of pixels in an image. Determination of nonbackground pixels in an image requires computation of image gradients at all pixels, which is a linear function of the number of pixels in the image. Subdivision of nonbackground pixels into different regions and fitting a line to pixels within each region is linear function of the number of nonbackground pixels. If one-third of pixels in an image represent the nonbackground pixels, the computational

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_119_0.png)

Figure 4.12 (a)–(f) Line segments of lengths 50 pixels and longer detected in the images in Fig. 4.1 by Algorithm 4.8. Correctly detected lines are shown in green, while incorrectly detected lines are shown in red.

Table 4.8 Performance measures of Algorithm 4.8 when using the images in Fig. 4.1.

| Figure 4.12 | TME | TPR | FPR | ADE | APE | ALL |
|---|---|---|---|---|---|---|
| (a) | 0.06 | 1.0 | 0.56 | 0.10 | 0.96 | 297 |
| (b) | 0.08 | 1.0 | 0.59 | 0.12 | 0.98 | 296 |
| (c) | 0.09 | 1.0 | 0.64 | 0.54 | 1.32 | 150 |
| (d) | 0.12 | 0.50 | 0.50 | 0.73 | 1.10 | 149 |
| (e) | 0.17 | 0.25 | 0.33 | 0.81 | 0.92 | 83 |
| (f) | 0.19 | 0.25 | 0.20 | 0.10 | 1.48 | 68 |

Only line segments of lengths 50 pixels and longer are used in the calculation of the performance measures. TME, computation time in seconds; TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; and ALL, average line length.

complexities of Algorithms 4.7 and 4.8 will still be a linear function of the number of pixels in the image.

## 4.8 Comparison of the Line Detection Algorithms

In the preceding sections, the performance measures of eight line detection algorithms were determined on a set of synthetically generated images. In this section, these performance measures will be compared to determine the strengths and weaknesses of the algorithms. Also, the quality of lines detected by the algorithms in natural images will be compared.

### 4.8.1 Sensitivity to Noise

To compare the TPRs of Algorithms 4.1–4.8, the TPR values in Tables 4.1–4.8 at different noise levels are plotted in Fig. 4.13a. At low noise levels, the parametric-line-based Algorithm 4.3, the curve fitting-based Algorithm 4.6, and the region subdivision based Algorithm 4.8 are the best performers. At high noise levels, the contour tracing and subdivision-based Algorithm 4.5 and the curve-fitting-based Algorithm 4.6 coincide to produce the highest TPR, followed by the Hough transform using the slope and y-intercept equation of lines Algorithm 4.3. Considering all noise levels, Algorithm 4.6 is the best followed by Algorithms 4.3 and 4.2.

Similarly, the FPR measures of the algorithms reported in Tables 4.1–4.8 are plotted in Fig. 4.13b. At very low noise levels, the Hough transform–based Algorithms 4.1 and 4.2, the curve-fitting-based Algorithm 4.6, and the parametric-line-based Algorithm 4.3 are the best performers. At high levels of noise, Algorithm 4.3 is the best followed by Algorithm 4.6. Considering all noise levels, Algorithm 4.3 is the best followed by Algorithm 4.6. By focusing on identifying points that fall on a line, Algorithm 4.3 avoids detecting false lines. By reducing/removing digital noise among edges via curve fitting, Algorithm 4.6 avoids fragmentation of edge contours and creation of false lines.

### 4.8.2 Positional and Directional Errors

In the performance measures reported earlier, a line is considered correctly detected if its distance to the image center is less than or equal to 5 pixels. The average distance of correctly detected lines to the image center is then used as the positional error of an algorithm since all true lines should pass through the image center.

Assuming the equation of a detected line is $ax + by + c = 0$, the distance of the line to image center $(x_c,y_c)$ is computed from

$$
E(d)=\frac{|ax_{c}+by_{c}+c|}{\sqrt{a^2+b^2}}. (4.8)
$$
