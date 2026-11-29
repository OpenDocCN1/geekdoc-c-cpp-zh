or

```
P = R(-θ)(fp - T) + T.  (2.25)
```

Equation (2.25) shows the relation between a point p in the reference image and the corresponding point P in the original test image. Although f shows the transformation obtained for registering the rotated test image to the reference image, Eq. (2.25) shows the relation between the original reference and the original test images. For each point p in the reference image, Eq. (2.25) finds the coordinates of the corresponding point P in the original test image. This makes it possible to resample the original test image to the geometry of the reference image pixel by pixel.

It should be mentioned that if the estimated rotational difference between two images is off by a few to several degrees, the image reorientation step described in this chapter can still help the registration process. The transformation f determined by a registration method includes the residual rotation. Therefore, any inaccuracy in estimation of the rotational difference between images becomes a part of f that is determined by a registration method. Many registration methods can tolerate small rotational differences between images although they may fail under larger rotational differences.

To tell whether a computed rotational difference between two images is correct or not, the rotational difference between the images can be determined at different resolutions of the images and if similar results are obtained, it can be concluded that the estimated rotational difference is highly likely to be correct. If inconsistent results are obtained, the true rotational difference between the images cannot be determined with sufficient certainty and a method that can register images independent of their rotational difference should be used.

# 2.7  Discussion

Knowledge about the rotational difference between two images facilitates registration of the images. Although rotationally invariant measures, such as invariant moments [12], can be used to find homologous neighborhoods in images independent of the rotational difference between the images, such measures depend on intensities and intensity gradients that may vary from one image to another. Moreover, rotationally invariant measures are small in number and computationally expensive when compared to measures that are not rotationally invariant.

Local image descriptors have been developed [13–16] that first locate a local neighborhood based on its orientation and then determine features of the neighborhood. These descriptors are often centered at dark or bright blobs that do not have a strong orientation. Use of intensity gradients that are based