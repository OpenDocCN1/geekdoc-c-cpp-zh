
- 21 Y. Li and C. H. Davis, Pixel-based invariant feature extraction and its application to radiometric co-registration for multi-temporal high-resolution satellite imagery, *IEEE Journal of Selected Topics Applied Earth Observation and Remote Sensing*, 4(2):348–360, 2011.

- 22 L. Hu, J. Ye, Y. Feng, and Y. Zhang, Registration for long-term multi-temporal remote sensing images under spatial constraints from historical data, in *IEEE International Symposium Geoscience and Remote Sensing (IGARSS)*, 4836–4839, 2015.

- 23 L. I. Coulter, D. A. Stow, and S. Baer, A frame center matching technique for precise registration of multitemporal airborne frame imagery, *IEEE Transactions on Geoscience and Remote Sensing*, 41(11):2436–2444, 2003.

- 24 H.-M. Chen, P. K. Varshney, and M. K. Arora, Performance of mutual information similarity measure for registration of multitemporal remote sensing images, *IEEE Transactions on Geoscience and Remote Sensing*, 41(11):2445–2454, 2003.

- 25 S. M. Moorthi, R. K. Gambhir, I. Misra, and R. Ramakrishnan, Adaptive stochastic gradient descent optimization in multi temporal satellite image registration, in *Recent Advances in Intelligent Computational Systems (RAICS)*, 373–377, 2011.

- 26 J. M. Murphy, J. Le Moigne, and D. J. Harding, Automatic image registration of multimodal remotely sensed data with global shearer features, *IEEE Transactions on Geoscience and Remote Sensing*, 54(3):1084–1087, 2015.

## 12 Open Problems and Research Topics

In the preceding chapters, fundamentals of feature-based image registration were described and a number of applications of image registration were discussed. In this final chapter, open problems in image registration are identified and some of the problems are suggested as topics of research for students and researchers interested in gaining further expertise in image registration.

To register two images, a number of steps must be completed. If any of the steps fails, the entire process fails. A robust image registration system should have redundant and alternate methods so that if one method fails another method can take its place and complete the process. It is possible to find an image pair where none of the methods reported in the literature can satisfactorily register them. Following are some of the causes of image registration failures for which there are no satisfactory solutions.

### 12.1 Finding Rotational Difference between Multimodality Images

Since images in different modalities have different structures, homologous features are rarely detected in the images. For this reason, template matching becomes the method of choice in finding homologous points in multimodality images. For template matching to work, however, images must have the same scale and orientation. Scale difference between images is not a problem if pixel dimensions are known. By resampling the test image to the scale of the reference image, both images can be made the same scale; however, rotational difference between the images remains a problem, which should be solved before finding homologous points in the images by template matching.

In Chapter 2, a method for determining the rotational difference between images in the same modality was described. The method may work for some multimodality images, but it may fail for others. There is a need to develop a robust method that can determine the rotational difference between images of a scene captured by different sensors.

It is possible to rotate one image with respect to the other in small steps, find the translational difference between the images at each rotational step, and find the rotation amount where the images produce the highest match rating. When registering 2-D images, an exhaustive search is required in the 3-D parameter space: one dimension representing the rotation angle and the remaining two dimensions representing translations along x and y.

*Are there rotation-invariant similarity/distance measures that can be calculated between images in different modalities?*

### 12.2 Designing a Robust Image Descriptor

Establishing initial (putative) correspondence between feature points in two images is essential in achieving the speed required to register the images within a reasonable time. The larger the true positive rate of initial homologous points, the more reliable will be the final homologous points from which the transformation parameters are determined.

When the images to be registered are in the same modality, feature points can be detected in the images and image descriptors centered at the points can be used to find initial correspondence between the points. When the images are in the same modality, but the scene has gone through radiometric changes, descriptors generated at the same point in the images may be quite different because the descriptors capture local information about intensity gradients in the images.

Many of the so-called rotation-invariant descriptors do not produce similar descriptors for homologous neighborhoods in images taken from different views of a scene. Intensity gradients are used to determine the dominant orientation of a local neighborhood, and from the results in Chapter 2, we know that intensity gradients do not provide accurate directional information about a neighborhood and scan direction can greatly influence the outcome.

Dominant orientations determined from intensity gradients for the same neighborhood in two images will likely be different, especially when the images have radiometric differences. This inaccuracy in estimation of the dominant orientation of a neighborhood results in a reduction in the number of correct homologous points and, consequently, an increase in the false-negative rate.

Even when dominant orientations for a neighborhood in two images are correctly determined, when the images have radiometric differences, corresponding pixels have different intensity gradients. That means, when the histogram of intensity gradients is computed within each sector of a descriptor of the kind shown in Fig. 12.1, different histograms are obtained for corresponding sectors, producing a poor match rating at homologous points. This contributes to an increase in the false-negative rate. By having a high false-negative rate,

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_429_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_429_1.png)

(a)
(b)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_429_2.png)

current image descriptors miss many correct homologous points, leaving too few homologous points to register the images.

To produce a high true-positive rate, a descriptor is required that is truly rotation invariant. Descriptors that rely on intensity gradients to determine the dominant orientation of a neighborhood quantize the neighborhood into sectors that partition the rotation angle into multiples of 30° or 45°. Any inaccuracy in determining the orientation of a neighborhood results in a descriptor that does not accurately portray the properties of the neighborhood. Descriptors are needed that are composed of rotation-invariant features. In Section 5.3.4, a number of features suitable for the design of a rotation-invariant descriptor was described. There is a need to find more rotation-invariant features. Also, there is a need to find an effective means of measuring the similarity/distance between descriptors that are composed of features of different types and magnitudes.

### 12.3 Finding Homologous Lines for Nonrigid Registration

In Chapter 7, algorithms for finding homologous feature points for nonrigid registration was described. It should also be possible to find homologous lines in images with nonlinear geometric differences and use the homologous lines to elastically register the images. The line correspondence algorithms described in Chapter 6 require that the geometries of the images be related by a global homography. The algorithms are restricted to images taken from about the same view direction of a 3-D scene or from different view directions of a 2-D scene. To register images taken from different views of a 3-D scene using lines, algorithms that can establish correspondence between lines within local neighborhoods in images are required.
