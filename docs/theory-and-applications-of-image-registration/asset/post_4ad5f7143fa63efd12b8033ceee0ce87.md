
- 80. A. Goshtasby, *Image Registration: Principles, Tools, and Methods*, Springer, 2012.

- 81. A. Heyden and K. Rohr, Evaluation of corner extraction schemes using invariance methods, in *Proceedings of the 13th International Conference on Pattern Recognition (ICPR '96)*, Vienna, Austria, Vol. 1, 895–899, 1996.

- 82. F. Mokharian and F. Mohanna, Performance evaluation of corner detectors using consistency and accuracy measures, *Computer Vision and Image Understanding*, 102:81–94, 2006.

- 83. P. Moreels and P. Perona, Evaluation of features detectors and descriptors based on 3D objects, in *Proceedings of International Conference on Computer Vision*, Vol. 1, 800–807, 2005.

- 84. P. K. Rajan and J. M. Davidson, Evaluation of corner detection algorithms, in *IEEE Proceedings of the 21st Southeastern Symposium on System Theory*, pp. 29–33, 1989.

- 85. C. Schmid and R. Mohr, Local gray-value invariants for image retrieval, in *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 19(5):530–535, 1997.

- 86. C. Schmid, R. Mohr, and C. Bauckhage, Comparing and evaluating interest points, in *International Conference on Computer Vision*, 230–235, 1998.

- 87. C. Schmid, R. Mohr, and C. Bauckhage, Evaluation of interest point detectors, *International Journal of Computer Vision*, 37(2):151–172, 2000.

- 88. T. Tuytelaars and K. Mikolajczyk, Local invariant feature detectors: a survey, *Foundations and Trends in Computer Graphics and Vision*, 3(3):177–280, 2007.

## 4

### Feature Line Detection

Similar to feature points, feature lines are geometric features that are resistant to radiometric changes and are useful in image registration. A line is defined by its orientation and its distance to the origin. A line in an image has endpoints; therefore, it is more precisely a line segment. Although the position and orientation of a line can be determined with a relatively high accuracy, the endpoints of a line displace due to noise and imaging view angle and so do not represent reliable features for image registration.

In addition to image registration, which is our main focus, lines can be used to detect vanishing points in an image [1, 2], calibrate multicamera systems [3], compress image data [4], navigate autonomous robots [5], establish correspondence between images of a scene [6–8], and recover the 3-D geometry of a scene from homologous lines in multiview images [9].

Literature on line detection is rich, starting with a method described by Hough in a US patent in 1962 [10]. To detect lines among a set of points in an image, Hough observed that if the image plane is treated like the xy-plane, point (x, y) on line y = mx + b maps to a line in the mb parameter space, and all points on line y = mx + b map to lines in the mb space that pass through point (m, b). By representing the mb space by an accumulator array, counting the number of lines that pass through each entry of the array, and identifying locally peak entries, the parameters of lines in the image are determined.

The line detection method of Hough works well when the lines have small slopes. For nearly vertical lines, since the slopes of the lines become very large, a very large accumulator is required to find the lines, which may not be possible to allocate.

To avoid use of very large accumulator arrays in the method of Hough, the points are processed twice: once using them as they are to find lines with slopes between −1 and 1, and another time using them after switching the x and y coordinates of the points. If a line with slope m′ and y-intercept b′ is obtained after switching the x and y coordinates of the points, the slope m and the y-intercept b of the line with the original x and y coordinates will be m = 1/m′ and b = −b′/m′.

Duda and Hart [11] suggested using the polar equation of lines instead of the slope and y-intercept equation of lines when finding lines among points. The polar equation of a line is $\rho = x \cos \theta + y \sin \theta$. A point in the xy space corresponds to a sinusoid in the $\rho$ parameter space and all points on line $\rho = x \cos \theta + y \sin \theta$ produce sinusoids that pass through point $(\rho, \theta)$ in the parameter space. By representing the $\rho\theta$ parameter space by an accumulator array, drawing a sinusoid in the $\rho\theta$ space for each edge point in the xy space, and counting the number of sinusoids that pass through each array entry, locations of the peak counts in the array are then used to determine the parameters of the lines in the xy space.

By representing the $mb$ or $\rho\theta$ parameter space by an accumulator array, drawing a line in the $mb$ space or a sinusoid in the $\rho\theta$ space for each point in the xy space, counting the number of lines or sinusoids that pass through each array entry, and finding locally peak entries, the parameters of lines in the xy space are estimated. Methods that find lines in an image in this manner are known as Hough transform-based methods.

Hough transform-based methods do not use the connectivity between the points to find the lines; they only use the coordinates of the points. There are methods that use the connectivity between the points to find the lines. These methods start with an edge image and by tracing each edge contour find straight segments, and approximate each segment by a line or line segment. The origin of these methods can be traced back to the work of Bellman [12], approximating a contiguous curve by a polygon in least-squares fashion. Pavlidis and Horowitz [13] adapted Bellman's method to the digital domain, approximating each edge contour by a sequence of lines in such a way that the maximum distance between the contour and the approximating lines stayed below a required distance tolerance.

A number of methods subdivide an image into regions with different gradient directions and find a line within each region. The origin of these methods can be traced back to the work of Roberts [14], reducing an image into a collection of line segments from which a polyhedral scene could be interpreted.

In the following sections, details of well-known line detection methods in the literature are provided. The characteristics of the methods are examined and their performances are compared quantitatively and qualitatively. To measure the performances quantitatively, synthetic images containing known lines are used, and to evaluate the performances qualitatively, various natural images of man-made scenes are used.

The synthetic images used in the experiments are shown in Fig. 4.1. Figure 4.1a shows an image of dimensions 821 × 821 pixels. All straight edges in this image pass through the image center: (410, 410). Lines with various orientations are included in the image to determine the ability of a line detector to find different line orientations. Intensities are assigned to pixels in the image in such a way that lines with different gradient magnitudes are obtained. Some methods use gradient directions and gradient magnitudes at the points to find the lines.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_91_0.png)

Figure 4.1 (a) A synthetically generated image with known straight edges. (b)–(f) Same as (a) but with added uniformly distributed zero-mean noise of amplitudes 5, 10, 20, 30, and 40, respectively. These images are of dimensions 821 × 821 pixels.

Points in an image can be represented by

$$x = r \cos \alpha + x_c, \tag{4.1}$$

$$y = r \sin \alpha + y_c. \tag{4.2}$$

where $(x_c,y_c)$ are the coordinates of the image center, which is considered the coordinate system origin, and $r$ is the distance of point $(x,y)$ to the origin determined from

$$r = \sqrt{(x - x_c)^2 + (y - y_c)^2}. \tag{4.3}$$

The angle of the line connecting pixel $(x,y)$ to the image center $(x_c,y_c)$ with the $x$-axis is computed from

$$\alpha(x,y) = \arctan\left(\frac{y - y_c}{x - x_c}\right). \tag{4.4}$$

Intensity $I$ is assigned to pixel $(x,y)$ in the image in Fig. 4.1a by calculating $\alpha$ at the pixel using Eq. (4.4) and looking up the corresponding intensity in the
