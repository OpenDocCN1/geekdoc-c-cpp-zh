
## 8 Volume Image Registration

### 8.1 Introduction

While a projective image represents a projection of a 3-D scene onto a plane and is represented by a 2-D array of numbers, a tomographic image is a 3-D array of numbers obtained from a sequence of 2-D cross sections of a 3-D object.

Volume elements (voxels) in a tomographic image are usually longer in the z direction than in the x and y directions. This is because the distance between adjacent pixels in a cross section is usually smaller than the distance between adjacent cross sections. To simplify various image registration steps, a tomographic volume is resampled to an isotropic volume with cubic voxels.

If voxels in a reference tomographic volume are of dimensions $d_{1}\times d_{1}\times d_{2}$ mm$^{3}$, and the volume is resampled to an isotropic volume with voxels of dimensions $d\times d\times d$ mm$^{3}$, the transformation required for this resampling will be

```
$\mathbf{R}=\left[\begin{array}{ccc} d_{1}/d & 0 & 0 \\ 0 & d_{1}/d & 0 \\ 0 & 0 & d_{2}/d \end{array}\right]. \tag{8.1}$
```

If voxel $\mathbf{p}$ in the isotropic reference volume has coordinates $(x, y, z)$, the intensity at the voxel will be the intensity at $\mathbf{p}^{\prime}=(x^{\prime}, y^{\prime}, z^{\prime})$ in the tomographic reference volume, where

```
$\mathbf{p}^{\prime}=\mathbf{Rp}. \tag{8.2}$
```

Therefore, to resample a tomographic volume into an isotropic volume, the intensity at voxel $\mathbf{p}$ in the isotropic volume is set to the intensity at $\mathbf{p}^{\prime}$ in the tomographic volume.

If the intensity at the voxel nearest to $(x^{\prime}, y^{\prime}, z^{\prime})$ in the tomographic volume is used as the intensity at $(x, y, z)$ in the isotropic volume, the resampling method is called nearest-neighbor. If $\mathbf{p}^{\prime}=(x^{\prime}, y^{\prime}, z^{\prime})$ is obtained from Eq. (8.2), $x^{\prime}$, $y^{\prime}$, and $z^{\prime}$ are usually floating-point numbers; therefore, the intensity at (round($x^{\prime}$), round($y^{\prime}$), round($z^{\prime}$)) in the tomographic volume is read and saved at $(x, y, z)$ in the isotropic volume. Nearest-neighbor resampling preserves original intensities, keeping the original tissue properties in the resampled volume, avoiding introduction of partial volume effects [1].

Similarly, the tomographic test volume is resampled to an isotropic volume with voxels the same size as voxels in the isotropic reference volume. If voxels in the tomographic test volume are of dimensions $D_t \times D_t \times D_t \text{ mm}^3$, to resample it to an isotropic volume with voxels of dimensions $d \times d \times d \text{ mm}^3$, the following transformation is needed:

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_311_0.png)

The intensity at voxel $\mathbf{P}=(X, Y, Z)$ in the isotropic test volume is set to the intensity at $\mathbf{P}'=(X', Y', Z')$ in the tomographic test volume, where

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_311_1.png)

Since $X'$, $Y'$, and $Z'$ represent floating-point numbers, the intensity of the voxel closest to $(X', Y', Z')$ is used as the intensity at $(X, Y, Z)$. More specifically, the intensity at $(\text{round}(X'), \text{round}(Y'), \text{round}(Z'))$ in the tomographic test volume is taken and saved at $(X, Y, Z)$ in the isotropic test volume.

Steps in registration of volumetric images are similar to steps in registration of 2-D images. In the remainder of this chapter, volumetric image will be referred to as volume or image. If two volumes are in the same modality, a set of points is detected in each volume, correspondence is established between the points, and from the coordinates of corresponding points in the volumes, a transformation model is determined to warp the test volume to the geometry of the reference volume, enabling spatial alignment of the volumes.

If the volumes are in different modalities, points are detected in the reference volume and the points are searched in the test volume by template matching using an appropriate similarity or distance measure.

Given a reference volume and a test volume with cubic voxels of the same size, in the following sections, the steps to register the volumes are provided. If the volumes are known to have translational and rotation differences, the volumes are registered by a rigid transformation. The rigidity constraint makes it possible to establish correspondence between points in the volumes by random sample consensus (RANSAC) [2] (Section 5.2.2).

If the volumes cannot be considered rigid bodies, information about the neighborhood of a point in the reference volume is used to find the same point in the test volume. Having a set of homologous points in the volumes, the parameters of an elastic transformation are determined and the test volume is resampled to the space of the reference volume, spatially aligning the volumes.

In the following sections, first, methods for detecting feature points in volumetric images are discussed. Then, methods for determining homologous points in images are detailed. Next, various transformation models for registration of volumetric images are described and examples of volume image registration are given. Finally, literature relating to volume image registration is reviewed.

### 8.2 Feature Point Detection

Many of the 2-D feature point detectors described in Chapter 3 can be extended to 3-D and used to detect feature points in volumes. In this section, extensions of some of the 2-D detectors to 3-D are discussed.

#### 8.2.1 Central Moments

As discussed in Section 3.2.1, central moments are more useful when intensity gradients rather than raw intensities are used. Locally extremum central moments detect highly detailed neighborhoods in an image. The centroids of such neighborhoods can be used as points. Central moments of intensity gradients of order pqr in an n x n x n region centered at (x0, y0, z0) in a volumetric image is computed from

```
\mu_{pqr}^{(x,y,z)}(x_0, y_0, z_0) = \sum_{x=x_0-n/2}^{x_0+n/2} \sum_{y=y_0-n/2}^{y_0+n/2} \sum_{z=z_0-n/2}^{z_0+n/2} (x - x_0)^p (y - y_0)^q (z - z_0)^r I_x(x, y, z), \quad (8.5)
```

where

```
I(x, y, z) = I_x^2(x, y, z) + I_y^2(x, y, z) + I_z^2(x, y, z) \quad (8.6)
```

is the intensity gradient magnitude at (x, y, z). To compute central moments for a spherical region of radius R centered at (x0, y0, z0), only values of x, y, and z in Eq. (8.5) that satisfy R \ge \sqrt{(x-x_0)^2 + (y-y_0)^2 + (z-z_0)^2} are used.

Central moments characterize the geometric properties of the gradient pattern centered at (x0, y0, z0). For each combination of p \ge 0, q \ge 0, and r \ge 0, where p + q + r \ge 1, a geometric property is obtained. By looking for local extrema of a property within a volume, locally unique gradient patterns are located in the volume.

Central moments are not rotation invariant. Therefore, they are suitable for registration of images with only translational differences. If the images are rotated with respect to each other, in order to detect the same physical points in the images, there is a need to use measures that are rotation invariant. Yang et al. [3] describe 3-D rotation-invariant Gaussian-Hermite moments that are independent of an image's orientation.

#### 8.2.2 Entropy

The entropy of intensities in a region depends on the distribution of the intensities within the region. To determine the entropy of a spherical region centered at a voxel in an image, first, the probability distribution of intensities within the region is determined. If $p(i)$ is the probability that a randomly selected voxel in the region will have intensity $i$, the entropy of the region is computed from

```
$$E = - \sum_{i=\min}^{\max} p(i) \log_2 p(i), \tag{8.7}$$
```

Probability $p(i)$ is the number of voxels with intensity $i$ divided by the total number of voxels in the region, and min and max in Eq. (8.7) are the minimum and maximum intensities in the region, respectively.

Points of locally maximum entropy represent centers of highly informative neighborhoods in a volume. This measure is rotationally invariant and can be used to detect the same points in images that are rotated with respect to each other.

#### 8.2.3 Log Operator

The Laplacian of Gaussian (LoG) operator in 3-D is defined by

```
$$\begin{aligned} \text{LoG} &= \frac{\partial^2 G(x,y,z)}{\partial x^2} + \frac{\partial^2 G(x,y,z)}{\partial y^2} + \frac{\partial^2 G(x,y,z)}{\partial z^2} \\ &= \frac{d^2 G(x)}{dx^2} G(y)G(z) + \frac{d^2 G(y)}{dy^2} G(x)G(z) + \frac{d^2 G(z)}{dz^2} G(x)G(y). \tag{8.8} \end{aligned}$$
```

The response of a LoG operator to a spherical blob reaches a peak when the scale of the LoG matches the size of the blob. The relation between the scale $\sigma$ of the LoG and the diameter $D$ of the blob is $D = 2\sqrt{3}\sigma$ by extending the result in [4] to 3-D.

Although the response of a LoG operator of scale $\sigma$ to a blob of diameter $D$ decreases as the difference between $D$ and $2\sqrt{3}\sigma$ increases, the same LoG operator may produce locally peak responses for blobs with diameters quite different from $D$ depending on the shape of the blob. For image registration purposes, one may let $\sigma = 2$ or 3 voxel units and mark voxels with locally maximum or minimum LoG responses as points. A voxel unit is considered to be the distance between adjacent voxels along the coordinate axes.

Centers of circular blobs make more reliable points than centers of irregularly shaped blobs. This is because by changing image resolution slightly, circular blobs and, therefore, their centers, remain stationary. An irregularly shaped or branching blob, however, may break into pieces when changing image resolution, displacing its center.

To detect stable points, those points that remain stationary under changes in $\sigma$ are kept and the rest are discarded. Therefore, after detecting points with
