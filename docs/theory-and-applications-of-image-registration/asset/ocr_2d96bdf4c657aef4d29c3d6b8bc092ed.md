In the following sections, first, methods for detecting feature points in volumetric images are discussed. Then, methods for determining homologous points in images are detailed. Next, various transformation models for registration of volumetric images are described and examples of volume image registration are given. Finally, literature relating to volume image registration is reviewed.

# 8.2 Feature Point Detection

Many of the 2-D feature point detectors described in Chapter 3 can be extended to 3-D and used to detect feature points in volumes. In this section, extensions of some of the 2-D detectors to 3-D are discussed.

# 8.2.1 Central Moments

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