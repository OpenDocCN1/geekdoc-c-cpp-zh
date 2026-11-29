
Similar to mutual information, the performance of joint entropy quickly falls with increased noise. The measure, however, remains relatively insensitive to intensity differences between images and, thus, is suitable for comparing multimodality images.

The computational complexity of joint entropy is on the order of 256^3 + n. It requires on the order of n comparisons to prepare the IDP and it requires on the order of 256^3 multiplications and logarithm evaluations to calculate the joint entropy from the obtained IPD.

### 5.5.7 Exclusive F-Information

Information exclusively contained in templates **x** and **y** when observed jointly is known as exclusive F-information (EFI). EFI(**x**,**y**) is related to SIE(**x**,**y**) and SMI(**x**,**y**) by [59]

EFI(**x**,**y**) = SIE(**x**,**y**) − SMI(**x**,**y**). (5.91)

Since SMI can be computed from SE and SIE [47],

SMI(**x**,**y**) = SE(**x**) + SE(**y**) − SIE(**x**,**y**), (5.92)

we obtain

EFI(**x**,**y**) = 2SIE(**x**,**y**) − SE(**x**) − SE(**y**). (5.93)

The larger the EFI between templates **x** and **y**, the more dissimilar the templates will be.

## 5.6 Template Matching

A template is a part of an image that we would like to find in another image. It can be an image patch or a shape in the form of a contour or a curve. By taking a template centered at each feature point in reference and test images and by finding the correspondence between the templates, homologous feature points will be obtained in the images.

In Section 5.3, use of descriptors to find homologous points in images was discussed. In this section, circular windows centered at the feature points are used as templates and, by matching templates in the images, homologous feature points are identified in the images.

The images used in template matching should be in the same scale. If the scales of the images are known, one image can be resampled to the scale of the other. Although templates can have any shape, if they are circular, the matching process will treat all directions similarly, and when the images are rotated with respect to each other by an unknown angle, it is not possible to contain the same scene parts in two rectangular windows with coinciding centers.

Given a template from the reference image, if no information about the location of the matching template in the test image is available, the template needs to be searched over the entire test image. This can be very time consuming, and to speed up the process, coarse-to-fine and multistage strategies have been proposed. If some information about the location of the matching template is available, a search can be carried out accordingly. For instance, in stereo images, given a template in one image, a search is carried out only along the corresponding epipolar line in the conjugate image [60].

There are two main factors to consider in template matching: (1) the choice of the similarity/distance measure and (2) the search strategy for the correspondences. The similarity/distance measure is chosen by taking the properties of the reference and test images into consideration. Various similarity/distance measures suitable for template matching were discussed in Sections 5.4 and 5.5. Search strategies in template matching include (1) coarse-to-fine matching, (2) multistage matching, (3) rotationally invariant matching, and (4) Gaussian-weighted matching.

### 5.6.1 Coarse-to-Fine Matching

The idea behind coarse-to-fine matching is to reduce the resolution of the images sufficiently to enable determination of approximate match positions. Then, use images at a higher resolution to refine the match positions, and repeat the process until correspondence is found in the images at the highest resolution.

The coarse-to-fine search strategy is depicted in Fig. 5.8. The reference and test images at the bottom level (Level 0) represent the images at the highest resolution. The resolution of both images is reduced by a factor of 2 to obtain

Figure 5.8 An image pyramid created for coarse-to-fine matching.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_184_0.png)

images at Level 1. If the images are still large, the resolution of the images is reduced by a factor of 2 to obtain images at Level 2. Small templates are selected at the top level in the reference image and searched for in the test image at the same level. If the best match position of the template in the test image is (x, y), when going down the pyramid by one level, the best match position will be somewhere near (2x, 2y). Therefore, to localize the search at one level below the top, the search is performed within a 3 × 3 neighborhood centered at (2x, 2y).

It is possible for the second best match at Level i to be the best match at Level i − 1; therefore, instead of searching at lower levels only for the best match position found at Level i, a small percentage, such as 5%, of best match locations at Level i is searched at Level i − 1, until the search is completed at the highest resolution at Level 0.

Note that at the bottom level where template is the largest and takes the most time, only a small percentage of the locations is searched. The time spent in higher levels is generally much smaller than the time spent at Level 0 because the search space is considerably reduced. Therefore, coarse-to-fine template matching can save considerable computation time. Note that because not all locations at the highest resolution are searched, the possibility that the obtained best match being a false match exists.

### 5.6.2 Multistage Matching

The image smoothing involved in creating lower-resolution images in coarse-to-fine matching changes image properties, and for highly textured images, change in properties could result in poor matches. To search the images at their original resolutions, first, a portion of a template from the reference image is searched in the test image to find the likely match positions. Then, search is repeated at a small percentage (such as the 10%) of the highest matches using a larger portion of the template, and the process is repeated until, at the last stage, the entire template is searched in the test image at most likely locations.

The multistage search strategy is depicted in Fig. 5.9. First, using a small portion of a template in the reference image search is carried out over the entire test image. The n1 highest match-rating locations are identified, shown in the darker shade in Fig. 5.9a. Using a larger portion of the template, a search is made among the n1 locations, and n2 < n1 of the best match locations are identified, shown in the darker shade in Fig. 5.9b. Finally, a search is made among the n2 locations using the entire template to find the best match position of the template within the test image, shown by a dot in Fig. 5.9c. A two-stage template search based on CC has been described in [61].

If circular templates are used, a small circular portion of each template is used in the search. For example, if the radius of templates in the reference image is

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_186_0.png)

Figure 5.9 Finding the best match position of a template from the reference image in the test image using a three-stage template matching process.

30 pixels, in stage 1 in Fig. 5.9a, the center circular region of radius 10 pixels of the template is used to find likely match positions in the test image. In stage 2 in Fig. 5.9b, the center circular region of radius 20 pixels of the template is used to narrow down the search, and in stage 3 in Fig. 5.9c, the entire template is searched in the test image within the shaded area to find the best match position for the template.

### 5.6.3 Rotationally Invariant Matching

The match rating between two templates is determined using a similarity or a distance measure. The templates are assumed to be the same size and cover the same scene area. Once corresponding circular neighborhoods are identified in the images, their centers are used as homologous points. Often, the rotational difference between the images to be registered can be determined through the dominant orientation detection method discussed in Chapter 2. In such a situation, the test image is first resampled to the orientation of the reference image and then template matching is performed.

Often the scale difference between two images can be determined from their pixel dimensions. To register the images, the main problem then becomes one of finding the translational and rotational differences between the images. To find corresponding templates in rotated images, either the rotational difference between the images is determined and one image is resampled to the orientation of the other, or a rotationally invariant similarity/distance measure is used to match the templates.

When the images are in the same modality but are rotated with respect to each other by θ, homologous templates with coinciding centers will be rotated with respect to each other by θ also. Rotational difference between the images can be determined from the difference in their dominant orientations. Knowing the rotational difference between the images, the rotational difference between templates in the images will be known.
