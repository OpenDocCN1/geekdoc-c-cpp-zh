
![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_1.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_2.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_3.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_4.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_207_5.png)

Figure 5.15 (a and b) Aerial images of a relatively flat suburban area. These images are courtesy of Image Registration and Fusion Systems. One hundred feature points are detected in each image. (c and d) Initial homologous points obtained by matching color histograms of circular regions centered at the points. Homologous points are shown with the same color. Registration of the images with the affine transformation obtained by (e) RANSAC and (f) the LMS estimator when starting with the homologous points obtained by RANSAC.

Consider the reflectance and infrared images in Fig. 5.16a and b. Fifty points are detected in the reflectance image and the points are located in the infrared image by template matching using mutual information as the similarity measure. Twenty-four of the points in the reflectance image appear in the infrared image as shown in Fig. 5.16c and d.

Registration of the images by an affine transformation with the parameters determined by the OLS estimator is depicted in Fig. 5.16e, and registration of the images using the same homologous points with parameters determined by the LMS estimator is depicted in Fig. 5.16f. The mutual information between registered images within their overlap areas is 0.298 when using OLS and is 0.292 when using LMS. In this case, because OLS uses all homologous points to find the affine parameters, it produces a slightly better registration compared to LMS, which uses only half of the homologous points. Visually, the two registrations are indistinguishable.

If the images from which the points are obtained are not available, but the true homologous points are known, the results obtained by a correspondence algorithm can be compared to known homologous points to measure the accuracy of the algorithm.

Suppose $N$ points are available in the reference image, of which $M\leq N$ also appear in the test image; therefore, the number of true homologous points is $M$. Suppose a correspondence algorithm finds $N_{1}$ homologous points, of which $M_{1}$ are correct and the remaining $M_{2}=N_{1}-M_{1}$ are incorrect; therefore, the number of true positives is $TP=M_{1}$ and the number of false positives is $FP=M_{2}$. This shows that the number of homologous points missed, or the false negative is $FN=M-M_{1}$. The number of points in the reference image without a correspondence in the test image is $N-M$, and considering that $FP=M_{2}$, the number of true negatives will be $TN=N-M-M_{2}$. These measures are shown in the confusion matrix in Fig. 5.17.

Some of the performance measures of the correspondence algorithm are

TPR = TP/(TP + FN) = $M_{1}$/$M$, (5.131)

FNR = FN/(TP + FN) = $(M-M_{1})$/$M$, (5.132)

FPR = FP/(FP + TN) = $M_{2}$/$(N-M-M_{2})$ = $M_{2}$/$(N-M)$, (5.133)

TNR = TN/(FP + TN) = $(N-M-M_{2})$/$(N-M)$, (5.134)

ACC = $(TP + TN)$/$(TP + FN + FP + TN)$ = $(M_{1}+N-M-M_{2})$/$N$. (5.135)

For example, if $N=50$ points are available in the reference image, of which 30 also appear in the test image, then $M=30$. If an algorithm finds 25 homologous points, of which 20 are correct and 5 are incorrect, then $M_{1}=20$

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_209_0.png)

Figure 5.16 (a) A reflectance image and (b) an infrared image of an area over Phoenix, Arizona. These images are courtesy of the US Geological Survey. Fifty points are detected in the reflectance image. Template matching has found correspondence to 24 of the points in the infrared image. Homologous points in the images are shown in (c) and (d) with the same color. (e and f) Registration of the images by the affine transformations obtained by the OLS and LMS estimators, respectively.

| | True correspondences | True outliers | Total |
|---|---|---|---|
| Observed correspondences | TP = $M_{1}$ | FP = $M_{2}$ | $N_{1}$ |
| Observed outliers | FN = $M-M_{1}$ | TN = $N-M-M_{2}$ | $N-N_{1}$ |
| Total | $M$ | $N-M$ | $N$ |

Figure 5.17 Confusion matrix of a correspondence algorithm. $N$ is number of points in the reference image, $M$ is the number of true homologous points, $N_{1}$ is the number of observed homologous points, $M_{1}$ is the number of observed homologous points that are correct, and $M_{2}$ is the number of observed homologous points that are incorrect.

and $M_{2} = 5$. Knowing these values, we find TPR = 20/30, FNR = 10/30, FPR = 5/20, TNR = 15/20, and ACC = 35/50. Therefore, the accuracy of the correspondence algorithm is 35/50 or 0.7.

The accuracy of a correspondence algorithm can be determined using simulation data. The points detected in an image can be used as points in the reference image. Points in the test image can be obtained by transforming the reference points by an appropriate transformation model. The transformation model should represent the kind of transformation relating the geometries of the images to be registered.

Once a set of homologous points is determined in the images, a percentage of points in the test image can be randomly selected and removed. The removed points will contribute to false negatives. The same number of points can be randomly generated and added to the test image. These points will contribute to false positives. After finding homologous points in the images by an algorithm, by knowing the homologous points that are correct and the homologous points that are incorrect, and by finding the homologous points that have been missed by the algorithm, the correspondence accuracy of the algorithm can be determined from formula (5.135).

## 5.10 Further Reading

### RANSAC and outlier removal

The topic of point pattern matching has been studied extensively in computer vision. When the type of transformation relating feature points in the images is known, RANSAC is a preferred method for finding the homologous points and estimating the parameters of the transformation [2]. The computational complexity of RANSAC increases rapidly with the number of unknown parameters of the transformation, the number of points in each point set, and the percentage of outliers. Various methods to speed up RANSAC have been developed throughout the years [77–92].

When the geometric relation between two images is not known or the images have local geometric differences, spatial order has been suggested as a means to detect and remove the outliers [93]. By requiring corresponding points to have the same order when projected to a line but allowing distances between adjacent points to vary, it becomes possible to detect and remove the outliers, facilitating determination of homologous points in the images at the presence of local geometric differences between the images.

### Graph-based correspondence algorithms

Many point correspondence algorithms based on graph theory have been proposed. When the point sets are related by a rigid or a similarity transformation and the percentage of outliers is very small, graphs formed from the points, such as minimum-spanning tree, convex hull, or triangulation of the points, produce many similar subgraphs that can be used to find homologous points [94–106].

### Spectral-graph-theory-based correspondence algorithms

A number of correspondence algorithms analyze the singular values or eigenvalues of proximity matrices obtained from the points to find homologous points. These algorithms are known as spectral graph theory algorithms [107–117]. Spectral graph algorithms find homologous points in point sets by capturing the global similarity between the point sets.

### Correspondence algorithms using the epipolar constraint

A group of algorithms find homologous points in stereo images using the epipolar constraint [118–121].

### Other correspondence algorithms

Other algorithms that find homologous points in point sets use vector field consensus [122]; distance preserving hashes [123]; textual similarity [124]; feature learning [125]; structure from motion principle [126]; best-buddies count number of pairs of points in the point sets where each point is the nearest neighbor of the other [127]; exclusion principle in Gestalt theory [128]; matching orientation histograms [129], local color distributions [130]; expectation maximization [131]; minimization of an energy function [132]; inlier rate estimation [133]; relaxation matching [134–138]; and integer quadratic programming [139].

### Local image descriptors

In addition to the SIFT, GLOH, and histogram-based descriptors discussed in this chapter, histogram of oriented gradients (HOG) [140, 141], rotation-invariant feature transform (RIFT) [142], speeded-up robust features (SURF) [143], dense descriptor (DAISY) [144], binary robust invariant scalable keypoint descriptors (BRISK) [145], binary robust independent elementary features (BRIEF) [146] and its oriented fast version
