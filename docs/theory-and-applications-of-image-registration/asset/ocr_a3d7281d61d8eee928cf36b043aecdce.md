In homogenous coordinates, this relation can be written as

![](bbox=[0.15, 0.12, 0.85, 0.18])

Following the steps used to determine homography parameters from line parameters, we find the relation between the affine parameters and the parameters of homologous lines to be

![](bbox=[0.2, 0.3, 0.8, 0.35])

The parameters of three homologous lines in reference and test images are needed to find the affine transformation to register the images. No two lines in each image should be parallel.

When the images are related by a similarity transformation, since $f_{3}=-f_{1}$ and $f_{4}=f_{0}$, Eqs. (6.22) and (6.23) become

![](bbox=[0.2, 0.52, 0.8, 0.57])

Equations (6.24) and (6.25) contain four unknown parameters: $f_{0}, f_{1}, f_{2}$, and $f_{5}$. It appears that two homologous lines should be sufficient to find the four unknown parameters of the similarity transformation; however, use of two homologous lines is not sufficient to find the scale ratio between the images. To find the scale ratio between two images, three homologous lines are required. Three equations are created using the parameters of three homologous lines in either (6.24) or (6.25). The fourth equation is created from the equation not used and the parameters of one of the homologous lines. Two out of the three lines can be parallel when finding the similarity transformation parameters. Distances between parallel lines in the images contain information about the scale ratio between the images.

If the images are related by a rigid transformation, since the images are in the same scale and the only unknowns are the rotation and translation parameters, it is easier to use the polar equation of lines where a line is defined by its orientation and its distance to the origin: $x\cos\alpha+y\sin\alpha=\rho$. Parameter $\alpha$ shows the angle of the normal to the line with a x-axis and parameter $\rho$ shows the distance of the line to the origin. This line can be more generally written as

![](bbox=[0.3, 0.84, 0.85, 0.86])

where $a^{\prime}=\cos\theta$, $b^{\prime}=\sin\theta$, and $c^{\prime}=-\rho$. Note that a line in the form of Eq. (6.26) requires that $\sqrt{a^{2}+b^{2}}=1$. In homogenous coordinates, this line