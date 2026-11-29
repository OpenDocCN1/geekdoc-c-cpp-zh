
following table:

| α (x, y) | I(x, y) | α (x, y) | I(x, y) |
|---|---|---|---|
| if 0 ≤ α < π/16 | 200 | if π/2 ≤ α < 9π/16 | 200 |
| if π/16 ≤ α < π/8 | 100 | if 9π/16 ≤ α < 5π/8 | 100 |
| if π/8 ≤ α < π/4 | 50 | if 5π/8 ≤ α < 3π/4 | 50 |
| if π/4 ≤ α < π/2 | 25 | if 3π/4 ≤ α < π | 25 |

(4.5)

When π ≤ α < 2π, intensities are assigned to pixels by letting α = α − π. After calculating intensities of pixels in the image in this manner, intensities of pixels inside the disc of radius 100 are set to 0 and intensities of pixels outside the disc of radius 400 are also set to 0 to obtain the image shown in Fig. 4.1a. This image, therefore, contains straight edges of length 300 pixels, all passing through the image center at angles

0, π/16, π/8, π/4, π/2, 9π/16, 5π/8, 3π/4, π,
17π/16, 9π/8, 5π/4, 3π/2, 25π/16, 13π/8, 7π/4.    (4.6)

Not only are lines with different gradient directions created, lines with different gradient magnitudes are also created.

Uniformly distributed zero-mean noise of amplitudes 5, 10, 20, 30, and 40 are generated and added to image (a) to obtain images (b)–(f) in Fig. 4.1, respectively. More specifically, to obtain image (b), random numbers between −5 and 5 are generated and added to the intensities of pixels in (a). If by this addition, an intensity becomes less than 0, it is set to 0, and if it becomes greater than 255, it is set to 255. Similarly, images (c)–(f) are created.

Some methods only use the edge locations to find the lines. To produce data for such methods, the Canny edges [15] of the images in Fig. 4.1 are determined using a Gaussian smoother of standard deviation 2 pixels. Very weak edges are then removed to obtain the edge images shown in Fig. 4.2.

The measures used to evaluate the performances of various line detectors are true positive rate (TPR), false positive rate (FPR), average directional error (ADE), average positional error (APE), average line length (ALL), and computation time (TME). There are 16 line segments in the images in Fig. 4.1 or 4.2. If a line detector finds n lines, of which m are correct, the remaining n − m lines will be false. Therefore, TPR = m/16 and FPR = (n − m)/n. A line is considered correctly detected if it passes within 5 pixels of the image center and its orientation is within 5° of the directions shown in (4.6).

From among the correctly detected lines, the average distance to the image center is taken as APE. Also, the average absolute difference between angles of detected lines and their true angles is used as ADE. Average length of correctly detected lines is denoted by ALL. Finally, the time in seconds (TME) an algorithm takes to find lines in an image on a Windows PC with a Core i7 processor is used to measure the speed of the method.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_93_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_93_1.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_93_2.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_93_3.png)

Figure 4.2 (a)–(f) Canny edges of images (a)–(f) in Fig. 4.1 when using a Gaussian smoother of standard deviation 2 pixels and removing the weaker edges.

## 4.1 Hough Transform Using Polar Equation of Lines

Given a set of points:

p = {p_i : i = 1, ..., N},    (4.7)

where p_i = (x_i, y_i), we would like to find the lines hidden among the points.

Treating the image space as the Cartesian coordinate system with the origin at the image center, the polar equation of a line in the image space can be written as

ρ = x cos θ + y sin θ.     (4.8)

Parameter ρ shows the distance of the line to the origin, and parameter θ shows the angle between the normal to the line and the x-axis.

Steps involved in line detection by the Hough transform using the polar equation of lines are as follows. A represents an accumulator array, D is the diameter of the image, R = D/2, n represents the number of points that are within a small distance tolerance dr of the line with parameters (ρ, θ), n_min is the minimum number of points required on a detected line, and dρ and dθ represent distances between adjacent entries in the accumulator array in ρ and θ directions, respectively. Parameters ρ, dρ, dr, and R are in pixels and parameters θ and dθ are in degrees. Parameter θ varies between 0° and 180°. No distinction is made between lines with directions θ and θ + π as no information about intensity gradient directions at the points is used.

### Algorithm 4.1 Line detection by the Hough transform using the polar equation of lines

- 1. Initialize entries of array A[R/ρ, 180/θ] to 0.
- 2. For ρ = 0 to R − 1 by dρ and θ = 0 to 180 − 1 by dθ:
  - 2.1. Let n = 0.
  - 2.2. For k = 0, …, N − 1:
    - 2.2.1. Calculate d = (x_k − x_i) cos θ + (y_k − y_i) sin θ − ρ.
    - 2.2.2. If |d| ≤ dr, increment n by 1.
  - 2.3. Save n in A[ρ/dρ, θ/dθ].
- 3. Find local peaks in array A that are greater than or equal to n_min. If (p_i, θ_i) are the indices of a peak, the parameters of the line forming it are (ρ, dρ, θ, dθ) and the count at the peak shows the number of points in the xy space that belong to the line. To determine the points that have contributed to peak (p_i, θ_i), for k = 0, …, N − 1 calculate distance d_k = (x_k − x_i) cos (ρ/dθ) + (y_k − y_i) sin (θ/dθ) − ρ/dρ and if |d_k| ≤ dr add (x_k, y_k) to the list of points belonging to the line.

To find possible line segments within a detected line, identify connected segments that contain n_min or more points and fit a line to points within each segment by the least-squares method.

Note that Algorithm 4.1 does not use gradient directions at the points. It only uses the coordinates of the points to find the lines. As a result, the detected lines will not be directed. We will later add directions to the detected lines by examining the intensity gradient direction at the center of each line segment. Rather than drawing a sinusoid in the accumulator array for each point in the xy space, for each accumulator array entry, the number of points that produce sinusoids passing through the entry is found. An accumulator array is selected small enough to produce clear peaks but large enough not to merge peaks belonging to nearby parallel lines.

The location of a peak within the accumulator array can be determined more accurately by fitting biquadratic function

F(ρ, θ) = aρ² + bθ² + cρθ + dθ + eρ + f    (4.9)

to the ρ and θ values corresponding to the indices of the 3 × 3 entries centered at the peak together with values at the entries, and finding parameters a − f of the function by the least-squares method. Knowing the coefficients of function F, the location of the analytic peak can be determined by finding the partial derivatives of F with respect to ρ and θ, setting them to 0, and solving the two equations for ρ and θ. Doing so, we find that the analytic peak is at

θ = (2bd − ce)/(c² − 4ab)    (4.10)

ρ = (−2aθ + d)/c    (4.11)

The number and the quality of lines detected in an image by Algorithm 4.1 depend on four parameters: dρ, dθ, dr, and n_min. As dρ, dθ, and dr are increased, the method becomes more tolerant of digital noise, but may merge lines with similar ρ and/or θ parameters. As these parameters are decreased, the lines become more distinct, but the process can become sensitive to digital noise and miss some lines by breaking them into smaller segments. Parameter n_min represents the lower limit on the value at a peak to declare a line there. Note that a detected line may contain many line segments with possibly some isolated points that accidentally fall on the path of the line.

Figure 4.3a–f shows the lines detected using the edge images in Fig. 4.2 by Algorithm 4.1 when letting n_min = 50 pixels, dr = 2 pixels, dρ = 2 pixels, and dθ = 2°, respectively. The detected lines are overlaid with the original edge images of Fig. 4.2 to enable visual evaluation of the detected lines. Note that only the edge points in Fig. 4.2 are used to detect the lines. Correctly detected lines are shown in green, while incorrectly detected lines are shown in red.

The performance measures of Algorithm 4.1 when using the images in Fig. 4.2 are summarized in Table 4.1. Measures TPR, ADE, and APE remain about the same under increasing noise amplitude because the edges representing the lines are among the provided edges; however, measures FPR and TME increase with increasing noise level due to the increase in the number of

Table 4.1 Performance measures of line detection by Algorithm 4.1 when using the edge images of Fig. 4.2 and letting n_min = 50 pixels, dρ = 2 pixels, dr = 2 pixels, and dθ = 2°.

| Figure 4.3 | TME | TPR | FPR | ADE | APE | ALL |
|---|---|---|---|---|---|---|
| (a) | 0.51 | 0.69 | 0.00 | 0.94 | 0.95 | 292 |
| (b) | 0.68 | 0.69 | 0.08 | 0.70 | 0.95 | 279 |
| (c) | 0.94 | 0.63 | 0.17 | 0.75 | 0.92 | 284 |
| (d) | 1.05 | 0.63 | 0.23 | 0.90 | 1.04 | 268 |
| (e) | 1.82 | 0.50 | 0.56 | 1.05 | 0.95 | 247 |
| (f) | 2.08 | 0.75 | 0.57 | 1.02 | 1.03 | 172 |

TME, computation time in seconds; TPR, true positive rate; FPR, false positive rate; ADE, average directional error; APE, average positional error; and ALL, average line length.
