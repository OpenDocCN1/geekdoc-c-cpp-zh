
### Algorithm 8.2 Finding homologous points in images from coarse to fine

Given the rigid transformation $M$ relating the geometry of the reference volume to the geometry of the test volume at low resolution, feature points $\{\mathbf{P}_i': i = 1, \ldots, N_1\}$ in high-resolution reference volume and feature points $\{\mathbf{P}_i': i = 1, \ldots, N_2\}$ in high-resolution test volume, the scale ratio $s$ between low- and high-resolution volumes, and distance tolerance $D$ between two points (Eq. (8.21)) to consider them homologous points, this algorithm finds $m$ or more homologous points in the images at high resolution. If the algorithm cannot find at least $m$ homologous points in the images, it will report a failure.

- 1. For each point $\mathbf{p}'=(x', y', z')$ in the reference image, find the location of the homologous point $\mathbf{P}'=(X', Y', Z')$ in the test image using Eq. (8.23). If point $\mathbf{P}'$ falls within distance tolerance $D$ of a point in the test image, consider them homologous points. Suppose overall $n$ homologous points are obtained in this manner. If $n \ge m$, return the homologous points and stop. This happens when the images at high resolution are also related by a rigid transformation. Otherwise, let $i = 1$ and continue to Step 2.

- 2. Increment $i$ by 1 and replace $s$ with $s/2$. Then, subdivide the images into equal blocks as close to cubic as possible with the maximum of $i$ blocks in each direction, and determine the coordinates of block corners in the test images from the coordinates of block corners in the reference image using Eq. (8.23). Find homologous points within corresponding blocks by assuming corresponding blocks are low-resolution images. If overall $n$ homologous points are obtained from all corresponding blocks and $n \ge m$, return the homologous points and exit the program.

- 3. Repeat Step 2 until either the overall number of homologous points $n$ is equal to or greater than the required number of homologous points $m$, at which time report the homologous points and exit. Otherwise, if the number of homologous points obtained at an iteration is smaller than the number of homologous points obtained in the previous iteration, report failure and exit.

Algorithm 8.2 subdivides the images into smaller and smaller blocks until the relation between corresponding blocks can be approximated by a rigid transformation. Homologous points are obtained within corresponding blocks using the rigidity constraint in a RANSAC paradigm, and the process is continued until the required number of homologous points is obtained or the blocks become too small to contain sufficient points to produce useful homologous points, at which time a failure is reported and program is terminated.

Use of the rigidity constraint in corresponding neighborhoods makes it possible to detect incorrect homologous points at high resolution. If geometric difference between corresponding blocks is sufficiently small, Algorithm 8.2 detects and removes outliers that do not satisfy the local rigidity constraint within the required tolerances.

## 8.3.4 Finding the Final Homologous Points by Outlier Removal

Many of the initial homologous points obtained by matching descriptors at the feature points or by template matching may be correct; however, there may also be outliers that are mixed with the correct homologous points. There is a need to distinguish the correct homologous points from the outliers and remove the outliers before finding the transformation parameters from the homologous points.

Following the outlier removal algorithm described for 2-D images (Algorithm 7.2), an algorithm to remove outliers in volumetric images is described.

### Algorithm 8.3 Removing outliers in volumetric images

Given a set of initial homologous points $\{(x_i, y_i, z_i), (X_i, Y_i, Z_i) : i = 1, \ldots, N\}$ in two volumes, this algorithm removes the incorrect homologous points (outliers).

- 1. For each initial homologous point $(x_i, y_i, z_i)$, $(X_i, Y_i, Z_i)$, do Steps 1.1–1.4.

- 1.1 Find $n - 1$ points closest to $(x_i, y_i, z_i)$ in the reference image. If point $(x_j, y_j, z_j)$ in the reference image is initially found to correspond to point $(X_j, Y_j, Z_j)$ in the test image for $j = 1, \ldots, n - 1$, this step will determine the $n \le N$ initial homologous points that are surrounding point $(x_i, y_i, z_i)$ in the reference image.

- 1.2 From the $n$ initial homologous points obtained in Step 1.1, determine the parameters of a linear transformation model with components $X = ax + by + cz + d$, $Y = ex + fy + gz + h$, and $Z = ix + jy + kz + l$ relating the $n$ homologous points by a robust estimator, such as the LMS estimator (Section 5.7.3).

- 1.3 Let $E_{xi} = X_i - ax_i - by_i - cz_i - d$, $E_{yi} = Y_i - ex_i - fy_i - gz_i - h$, $E_{zi} = Z_i - ix_i - jy_i - kz_i - l$, and compute $E_i = \sqrt{E_{xi}^2 + E_{yi}^2 + E_{zi}^2}$.

- 1.4 If $E_i$ is smaller than the median error $E_{mr}$ in the LMS estimator and is also smaller than a required error tolerance $E_e$, keep the homologous point $(x_i, y_i, z_i)$, $(X_i, Y_i, Z_i)$. Otherwise, declare pair $(x_i, y_i, z_i)$, $(X_i, Y_i, Z_i)$ an outlier, remove it, and decrement $N$ by 1.

- 2. Repeat Step 1 on the remaining homologous points until no additional outliers are detected.

Parameter $n$ shows the local neighborhood size and should be taken large enough to contain sufficient correct homologous points to enable computation of parameters $a-l$ of the local linear transformation model. Assuming 50% of the initial homologous points are incorrect, minimum seven initial homologous points are needed so that the homologous pair producing the median error will more likely represent a correct homologous pair than an outlier.

Algorithm 8.3 is easier to implement compared to Algorithm 8.2 as it does not involve a coarse-to-fine analysis. It can be applied to the initial homologous points obtained from the original images. The outlier removal process has the ability to remove inaccurate homologous points also by appropriately lowering the error tolerance $E_c$. Once a set of homologous points free of outliers is obtained, the coordinates of the homologous points can be used to determine the parameters of an appropriate transformation model and register the images.

## 8.4 Transformation Models for Volume Image Registration

Given a set of points in the reference image
$$\{\mathbf{p}_i : i = 1, \ldots, n\} \quad (8.24)$$
and the corresponding points in the test image
$$\{\mathbf{P}_i : i = 1, \ldots, n\}, \quad (8.25)$$
we would like to determine transformation T such that
$$\mathbf{P}_i = \mathbf{T}(\mathbf{p}_i), \text{ for } i = 1, \ldots, n \quad (8.26)$$
or
$$\mathbf{P}_i \approx \mathbf{T}(\mathbf{p}_i), \text{ for } i = 1, \ldots, n. \quad (8.27)$$

The transformation satisfying (8.26) maps homologous points in the images exactly, while the transformation satisfying (8.27) maps homologous points in the images approximately. The former is more suitable when the homologous points are known to be very accurate, while the latter is more suitable when the homologous points are inaccurate. An approximating transformation not only smooths noise among the locations of homologous points but is also more efficient as it does not require the solution of large systems of equations to find the transformation parameters.

If the images can be considered instances of the same rigid body, the coordinates of homologous points in the images can be related by the transformation described by Eqs (8.16)-(8.18), conditioned matrix (8.19) to approximate a unitary matrix.

A transformation model for registration of 3-D images has three components: $T_x$, $T_y$, and $T_z$. For example, in a rigid transformation, Eq. (8.16) represents $T_x$, the $x$-component transformation, Eq. (8.17) represents $T_y$, the $y$-component transformation, and Eq. (8.18) represents $T_z$, the $z$-component transformation.

If a transformation is not rigid, it is called nonrigid. The nonrigid transformation used in registration of 2-D images can be extended to 3-D to register volumetric images. In the following section, the extension of the surface spline to volume spline and the extension of weighted linear approximation in 2-D to 3-D weighted rigid approximation for registration of volumetric images are shown. Volume spline represents an interpolating transformation, while weighted rigid is an approximating transformation. Weighted rigid rather than weighted affine is used because two medical images are rarely related by an affine transformation.

The problem of finding the parameters of a transformation for registration of two volumes can be converted into a volumetric data interpolation/approximation. Denoting the coordinates of point $\mathbf{p}_i$ by $(x_i, y_i, z_i)$ and the coordinates of point $\mathbf{P}_i$ by $(X_i, Y_i, Z_i)$, we can restate the problem of determining the transformation for registration of two volumes as follows. Given three sets of 4-D points:

$\{(x_i, y_i, z_i, X_i): i = 1, \ldots, n\}$,
$\{(x_i, y_i, z_i, Y_i): i = 1, \ldots, n\}$,
$\{(x_i, y_i, z_i, Z_i): i = 1, \ldots, n\}$,

we would like to find three functions, $T_x$, $T_y$, and $T_z$, that satisfy

$X_i = T_x(x_i, y_i, z_i)$,
$Y_i = T_y(x_i, y_i, z_i)$,
$Z_i = T_z(x_i, y_i, z_i)$,

or

$X_i \approx T_x(x_i, y_i, z_i)$,
$Y_i \approx T_y(x_i, y_i, z_i)$,
$Z_i \approx T_z(x_i, y_i, z_i)$,

for $i = 1, \ldots, n$, Equations (8.31)-(8.33) define the components of an interpolating transformation, while Eqs (8.34)-(8.36) define components of an approximating transformation. Since each component of a transformation can be determined independent of the other two, the same procedure can be followed three times to determine the three components of the transformation. Therefore, the common problem to be solved is as follows. Given a set
