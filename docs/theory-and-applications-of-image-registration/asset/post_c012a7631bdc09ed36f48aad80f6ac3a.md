
If two images cannot be related by a single homography, first, homologous neighborhoods in the images that can be related by a homography should be identified. Then, homologous lines should be determined within homologous neighborhoods in the images.

To find homologous neighborhoods in images with nonlinear geometric differences, the images should be sufficiently reduced in size so that homologous lines in the images can be related by a global homography. By having a global homography that relates the geometries of the images at low resolution, the homography to approximately relate the images at high resolution can be determined by appropriately scaling the homography parameters (Section 7.2.1). Then, a homography can be computed by RANSAC or a robust estimator to find homologous lines within each corresponding neighborhood in the images.

This process is demonstrated in Fig. 12.2. The green circular neighborhoods in the images show corresponding neighborhoods determined by matching lines in the images at low resolution. At high resolution, there is only a need to find homologous lines within homologous neighborhoods. Then, the images can be registered by a composite or a weighted sum of local homographies.

Rather than having a neighborhood of a fixed size, the size of a neighborhood can be taken in such a way as to include sufficient lines, such as 10 or 15. Once neighborhoods in the reference image, each containing a required number of lines is selected, the corresponding local neighborhoods in the test image can be determined from the global homography obtained by matching lines at low resolution. *Details of the algorithm to find homologous neighborhoods in images to enable determination of homologous lines in them need to be worked out and its performance in nonrigid registration should be evaluated.*

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_430_0.png)

**Figure 12.2** (a and b) The lines detected in two aerial images of a mountainous area. These images are courtesy of Image Registration and Fusion Systems. Green circular regions show homologous neighborhoods in the images that were estimated by matching the images at a lower resolution. The task is to find homologous lines in homologous regions.

## 12.4 Nonrigid Registration Using Homologous Lines

Although various nonrigid registration methods using homologous points were described in Chapter 7, no nonrigid registration method based on homologous lines was mentioned. This is because a method that can find the parameters of an elastic transformation from homologous lines is not available.

By knowing that each component of a transformation model represents an approximation, if the ability to approximate data lines can be developed, it will become possible to nonrigidly register images using homologous lines in images.

In [3], a method for recovering the geometry of a 3-D scene from 3-D line segments obtained by computer vision techniques was described. The method, in effect, approximates data lines by a 3-D surface, which can be treated as a component of an elastic transformation model. An example of this line approximation is given in Fig. 12.3.

Consider the range image shown in Fig. 12.3a. Intensities in the image show the elevations of points in a terrain scene. Lines detected in the image are shown in Fig. 12.3b. Elevations along each line segment make it possible to fit a 3-D line to points with coordinates $(x, y, F)$, with $F$ being the elevation of point $(x, y)$. A surface is then fitted to the 3-D lines. Views from the front and back of the approximating surface are shown in Fig. 12.3c and d, respectively. The 3-D lines from which the surface was obtained are also shown.

There is a need to evaluate the suitability of elastic transformations defined in terms of surfaces approximating 3-D lines in this manner. *Are transformations obtained from homologous lines more accurate than transformations obtained from homologous points in nonrigid registration? What are the strengths and weaknesses of transformation models obtained from homologous lines when compared to transformation models obtained from homologous points?*

## 12.5 Transformation Models with Nonsymmetric Basis Functions

The transformation models described in Chapter 7 for nonrigid registration are defined in terms of radial basis functions. Radial basis functions are symmetric and have a fixed shape and size. Surface (thin-plate) spline uses monotonically increasing (logarithmic) functions while moving least squares and weighted linear use monotonically decreasing (inverse squared distance) functions. Because basis functions of the same size are used everywhere in the approximation/interpolation domain, when density of feature points varies greatly across the reference image, the obtained transformation can produce large errors in areas where a low density of points is available.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_432_0.png)

Figure 12.3 (a) A range image with intensities showing elevations. This image is courtesy of NASA. (b) Lines detected in the range image. (c) Front and (d) back views of a surface approximating the 3-D line segments.

Rational basis functions adjust the size and shape of a basis function to the local density and organization of the points; therefore, rational basis functions are expected to approximate data better than radial basis functions when the density of points varies greatly across the approximation domain.

Consider points $\{\mathbf{p}_i = (x_i, y_i) : i = 1, \dots, N\}$ with associated data values $\{F_i : i = 1, \dots, N\}$. Approximation of the data by a function defined by rational Gaussian (RaG) basis functions $[4]$ can be written as

$F(x,y) = \sum_{i=1}^{N} g_i(x,y)F_i$ (12.1)

where

$g_i(x,y) = \frac{G_i(x,y)}{\sum_{j=1}^{N} G_j(x,y)}$ (12.2)

is the ith RaG basis function and $G_i(x, y)$ is a Gaussian of height 1 centered at $(x_i, y_i)$. When data points are irregularly spaced, rational basis functions stretch toward large gaps and shrink within small gaps to ensure that the sum of the basis functions everywhere in the approximation domain is 1.

To make the function defined by Eq. (12.1) interpolate the data, the heights of the Gaussians $\{A_i ; i = 1,\ldots,N\}$ are computed by solving the following system of $N$ linear equations:

$$\sum_{i=1}^{N} g_i(x_j,y_j)A_i = F_j \quad \text{for } j=1,\ldots,N. \tag{12.3}$$

In Eq. (12.1), if instead of $N$ data values $\{F_i ; i = 1,\ldots,N\}$ we use $M$ linear polynomials $\{L_j(x,y) ; j = 1,\ldots,M\}$, each fitting to local data, the following weighted linear approximation will be obtained:

$$F(x,y) = \sum_{i=1}^{M} g_i(x,y)L_i(x,y). \tag{12.4}$$

$L_i(x,y)$ can be considered a plane fitting to data points and associating data values in the jth neighborhood by the least squares method. $G_i(x,y)$ in $g_i(x,y)$ is a Gaussian of height 1 and standard deviation equal to the radius of the jth neighborhood containing $n$ points, with $n \ge 3$.

When $n = 3$, the centroid of the triangle is taken as the location of the basis function and the scale of the Gaussian is taken equal to the radius of the circumcircle of the triangle. Therefore, if data points are triangulated into $M$ triangles, Eq. (12.4) describes the function approximating the data values by a weighted linear approximation.

An example of RaG basis functions obtained from two triangulated data sets is shown in Fig. 12.4. A basis function adjusts to the shape and size of the triangle over which the basis function is defined. In this manner, a RaG basis function expands in areas where the density of points is low and shrinks in areas where the density of points is high.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_433_0.png)

**Figure 12.4** (a and b) Triangulation of two sets of points in the approximation domain. The centroid of each triangle is also shown. (c and d) RaG basis functions defined over the shaded triangles in (a) and (b), respectively. RaG basis functions adapt to the local density and organization of the points.
