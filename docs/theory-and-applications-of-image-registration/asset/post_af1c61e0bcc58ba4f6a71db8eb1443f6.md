
- 19. B. Dawant, G. E. Christensen, J. M. Fitzpatrick, and D. Rueckert, *Biomedical Image Registration: 5th International Workshop*, Springer, 2012.
- 20. J. C. Gee, J. B. Maintz, and M. W. Vannier, *Biomedical Image Registration: 2nd International Workshop*, Springer, 2003.
- 21. A. Goshtasby and J. Le Moigne, Image registration: an introduction, *Pattern Recognition*, 32(1):1–2, 1999.
- 22. A. Goshtasby, L. Staib, C. Studholme, and D. Terzopoulos, Nonrigid image registration, *Computer Vision and Image Understanding*, 89(2/3):109–113, 2003.
- 23. A. Goshtasby, *Image Registration: Principles, Tools, and Methods*, Springer, 2012.
- 24. D. L. G. Hajnal, J. V. Hill, and D. J. Hawkes, *Medical Image Registration*, CRC Press, 2001.
- 25. J. Le Moigne, N. S. Netanyahu, and R. D. Eastman, *Image Registration for Remote Sensing*, Cambridge University Press, 2012.
- 26. J. Modersitzki, *Numerical Methods for Image Registration*, Oxford University Press, 2003.
- 27. J. Modersitzki, *FAIR: Flexible Algorithms for Image Registration*, SIAM, 2009.
- 28. K. Rohr, *Landmark-Based Image Analysis: Using Geometric and Intensity Models*, Kluwer Academic, Boston, MA, 2001.

## 2 Image Orientation Detection

### 2.1 Introduction

Images that are in different orientations are the most difficult to register. Just as we can recognize objects in their upright poses more easily than in upside-down or rotated poses, computer algorithms can more easily locate patches in one image in another if the images are not rotated with respect to each other. To simplify the correspondence process, images have to be brought to the same orientation.

Unless an image contains a perfectly symmetric pattern, it will have a preferred orientation. Images of natural scenes often possess this property. If the preferred orientation of each image can be reliably determined, the images can be brought to the same orientation, simplifying the correspondence process. In the remainder of this chapter, preferred orientation will be referred to as orientation.

The orientation of an image depends on the geometric layout of the pattern within the image. If the images to be registered do not have a sufficient overlap, they may have different orientations. Images of a scene captured by different sensors may also have different orientations because the same scene can appear differently in the images. However, when the images are from the same sensor and there is significant overlap between the images, by knowing the orientations of the images, it should be possible to bring both images to the same orientation.

An image's (global) orientation is calculated from the aggregate of its local orientations, and a local orientation is determined from intensity gradients or geometric gradients in a small neighborhood. Since orientation is a geometric property, we will see that geometric gradients provide a more reliable means of estimating it than intensity gradients.

Radiometric and geometric noise can influence estimation of an image's orientation. Radiometric noise is usually zero-mean and can be reduced by image smoothing. However, geometric noise is not zero-mean, and if not removed, it can adversely influence estimation of an image's orientation.

To compare image orientation computations from intensity gradients and geometric gradients, consider the noise-free image in Fig. 2.1a. The image contains a solid circle with its radius taken in such a way that there would be 360 pixels on the boundary of the circle. Ideally, pixels along the boundary of the circle should produce uniform gradient directions between 0° and 359°. The histogram of intensity gradient directions of pixels with nonzero gradient magnitudes are shown in Fig. 2.1c in red. While there are many pixels with gradient directions that are a multiple of 45°, there are not any pixels at many other gradient directions.

Denoting the intensity at pixel (x, y) in image I by I(x, y), intensity gradient in x-direction will be I_x(x, y) = I(x + 1, y) − I(x, y), intensity gradient in y-direction will be I_y(x, y) = I(x, y + 1) − I(x, y), intensity gradient magnitude GM(x, y) will be

GM(x, y) = √(I_x²(x, y) + I_y²(x, y))    (2.1)

and intensity gradient direction θ(x, y) will be

θ(x, y) = arctan( I_y(x, y) / I_x(x, y) ).    (2.2)

By smoothing the image in Fig. 2.1a with a Gaussian filter of standard deviation 3 pixels and calculating the gradient directions at pixels with gradient magnitudes greater than 0.5, the blue histogram of Fig. 2.1c is obtained. A larger number of pixels belong to the blue histogram compared to the red histogram. Although there are no longer strong preferences toward 45°, 135°, 225°, and 315° orientations, there are still strong preferences toward orientations that are a multiple of 90°.

By increasing the radius of the circle by a factor of 2 so that there will be 720 pixels along the boundary of the circle as shown in Fig. 2.1b, the gradient direction histograms shown in Fig. 2.1d are obtained when using the original image (red) and the image after smoothing with a Gaussian filter of standard deviation 3 pixels (blue). The preference of gradient directions toward angles that are a multiple of 90° remains, making global orientation detection from the aggregate of local intensity gradient directions unreliable, even in the absence of radiometric noise. Local orientations determined by intensity gradients are biased toward the horizontal and vertical arrangement of pixels in an image—something that cannot be avoided irrespective of the level of intensity smoothing applied to the image.

A second example demonstrating the unreliable nature of intensity gradients in the estimation of an image's orientation is given in Fig. 2.2. The major axis of the ellipse in Fig. 2.2a makes a 30° angle with the horizontal axis. Therefore,

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_25_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_25_1.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_25_2.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_25_3.png)

Figure 2.1: (a) and (b) Solid circles with perimeters 360 and 720 pixels, respectively. The intensity of pixels within the circles is 200, while the intensity of pixels outside the texture is 100. (c) and (d) gradient direction histograms of images (a) and (b), respectively, before smoothing (red) and after smoothing with a Gaussian of standard deviation 2 pixels (blue).

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_26_0.png)

Figure 2.2 (a) A solid ellipse with its major axis making a 30° angle with the x-axis. (b) Intensity gradient direction histograms of image (a) before smoothing (red) and after smoothing with a Gaussian of standard deviation 3 pixels (blue).

the preferred orientation of the image is clearly 30° or 210°. Nonetheless, when local orientations are calculated using intensity gradients, the histograms shown in Fig. 2.2b are obtained when using the image as is (red) and the image after smoothing with a Gaussian of standard deviation 3 pixels (blue). Before smoothing, strong preferences are observed toward angles that are a multiple of 45°. After smoothing, the preferences are not as strong but are still there. Considering that the intensity gradient direction at a boundary pixel is normal to the boundary contour, the peak intensity gradient direction in this image should be 120° or 300°.

The circle and the ellipse images in these examples are free of radiometric noise. When an image of a scene is captured, radiometric and geometric noises are both present. Radiometric noise is primarily sensor noise, and geometric noise is the displacement of scene points from their true positions after being projected to the discrete image space. Radiometric noise can be reduced by image smoothing; however, geometric noise will not disappear with intensity smoothing and will be present as long as the created image has discrete pixel coordinates.

To reliably determine the orientation of an image, two problems must be solved. First, the image should be converted into a form that is independent of absolute intensities and so insensitive to changes in scene lighting. Second, the digital domain of an image should be taken to a continuous one to remove/reduce geometric noise. To achieve this, the concepts of geometric gradient and geometric smoothing are introduced.
