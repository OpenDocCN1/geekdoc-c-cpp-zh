
![](img/50a51346ec471db6f667fc996890a01c_107_0.png)

**FIGURE 3.13 (See color insert.):** Example showing registration of a moving image to a fixed image using various transforms (a single slice from a 3D volume is shown). Top row: fixed image, moving image, registered images using rigid body, affine, and deformable registration, respectively. Bottom row: image showing registered images and fixed image respectively to show accuracy of registration. Images courtesy of Xiaofeng Liu, GE Global Research.

incorrect registration are green or red. It is evident that the accuracy improves from rigid to affine to deformable registration. More examples of free-form deformable registration methods for medical imaging applications can be found in [30, 54].

Aligning images is a core requirement in many processing pipelines, and this section has outlined the main components of a registration framework. In combination with object detection and image segmentation, this leads to a powerful set of tools for analyzing images and for extracting features as demonstrated in the next section.

## 3.6 Feature Extraction

When a biological phenomenon is observed through an imaging device, the data collected contains a mix of effects, the most important of which are the characteristic biological phenomenon or object observed and the physical process that produces the images. For example, PET systems collect information about coinciding photon detections, which is the physical process that produces PET images. The underlying biological process of interest is the higher rate of consumption of glucose by cancer cells. The tagging of the glucose with a radioactive tracer initiates a chain of events that results in the emission of photons pairs with opposite moments, which reach the PET detectors virtually at the same time, producing the required coincident photon detections.

In a similar manner, feature extraction is the process of summarizing or converting raw image data into expressive representations that are more informative or show better association with an underlying biological phenomenon. The objective of such conversion is to highlight or make explicit in the data their most relevant elements with regard to a given task. For example, certain algorithms [18] rely on the extraction and matching of landmarks, e.g., SIFT features [22], for the purpose of image registration. Texture features such as Minkowski functionals [17] have been used for classification and detection tasks.

These examples demonstrate applications of carefully crafted features, with properties that are guaranteed by the feature design. Frequently, the design of such features is not feasible, since the most relevant elements of the data are not known a priori. In such cases, methods such as deep learning can reduce the burden of having to carefully design features and learn the most appropriate features for a given task from labeled data.

### 3.6.1 Object Features

In order to compute object features, a definition of an object must first be determined. Given a segmentation step such as those described earlier, the output is a set of foreground regions that are separated from the background. An algorithm such as connected components can be used to separate the foreground regions into individually labeled regions where each unique label indicates a unique object in the image.

Given individually segmented objects, a feature is a number that describes some aspect of an object. There are a large number of features that are defined in the literature, but they generally fall into the basic categories of shape, size, brightness, and texture. For example, in [10, 16] cells are classified into four phases of the cell life cycle using a number of extracted features followed by feature classification, and in [49] biologically relevant features are extracted that enable a range of feature studies based on these quantitative measures. We can use a function of one or more such features to model objects.

Table 3.1, adapted from [46], lists a number of common features and their mathematical definitions. In constructing features, it is convenient to first compute the image moments, which are particular averages of either binary objects (unweighted) or their pixel intensities (weighted). They are useful to describe objects and form the building blocks of many useful features of the objects. For example, they can be used to compute a variety of shape features such as volume and centroid, and they can also be used to compute the eigenvalues and eigenvectors of shapes, which can then be used to compute additional features such as eccentricity, elongation, and orientation.

```
M_{pq}(f) = \sum_{y=0}^{Y-1} \sum_{x=0}^{X-1} x^p y^q f(x,y) \quad (3.10)
```

where x and y are indices of the first and second dimensions of the function and f(x,y) is either a weighted (intensity) or unweighted (binary) image. For example, the volume (number of pixels or voxels) of an object can be computed as M_{00} when f(x,y) in Equation 3.10 is a binary image. And when f(x,y) represents the intensity image itself, M_{00} becomes the integrated intensity (sum of the intensities of an object). The mean of the intensity is simply the integrated intensity divided by the number of pixels, and other features of image intensity can also be easily computed such as standard deviation, min, max, median, and mode as well as features based on the intensity histogram.

The pixel locations of the object can be used to compute various bounding boxes as shown in Table 3.1. The bounding box is the smallest rectangle oriented along the x,y axes enclosing the object and is directly computed from the min and max locations of the image pixels. The oriented bounding box is the smallest rectangle (oriented along any direction) that encloses the shape. A brute force way to compute this would be to rotate the shape for a large number of angles and compute the angle that provides the smallest bounding box. But a much faster way is to use the eigenvectors and eigenvalues to compute the orientation of the object's major axis and then compute the bounding box along that axis.

Many other features, such as texture features, can be computed on objects and on full images, and new features continue to be designed and applied to problems in healthcare data analytics.

| Feature Name | Definition |
| :--- | :--- |
| **Shape Features** ($f$ is a binary image in Equation 3.10) | |
| Volume | $M_{0,0}$ |
| Centroid | $\begin{bmatrix} M_{1,0} \\ M_{0,0} \end{bmatrix}, \begin{bmatrix} M_{0,1} \\ M_{0,0} \end{bmatrix}$ |
| Axes length | $4\sqrt{\lambda_i / \lambda_0}, i=0, ..., D-1$ |
| Eccentricity | $\sqrt{\frac{\lambda_1 - \lambda_0}{\lambda_1}}$ |
| Elongation | $\frac{\lambda_1}{\lambda_0}$ |
| Orientation | $\tan^{-1} (\frac{v_1(1)}{v_1(0)})$ |
| **Intensity Features** ($f$ is an intensity image in Equation 3.10) | |
| Integrated intensity | $M_{0,0}$ |
| Intensity mean | $\frac{M_{0,0}}{M_{0,0}}$ |
| Weighted centroid | $\begin{bmatrix} M_{1,0} \\ M_{0,0} \end{bmatrix}, \begin{bmatrix} M_{0,1} \\ M_{0,0} \end{bmatrix}$ |
| **Bounding Boxes** | |
| Bounding box | [min(X), max(X), min(Y), max(Y), ...] |
| Bounding box size | [(max(X)-min(X)+1), (max(Y)-min(Y)+1), ...] |
| Oriented bounding box vertices | Bounding box along the major axis of the object |
| Oriented bounding box size | Bounding box size in rotated space |

Notes: X and Y are the set of coordinates of the pixels of an object, \(M_{pq}\) are the image moments, \(\lambda_1, \lambda_2, ..., \lambda_N\) are the eigenvalues, and \([v_0 \ v_1 \ ... \ v_N]\) are the eigenvectors. Further descriptions are given in the text.

### 3.6.2 Feature Selection and Dimensionality Reduction

Given that a large number of size, shape, texture, and other features can be measured, this can result in an explosion of features and begs the question: How many features should be used? For example, if we can get 90% accuracy in separating various classes of objects (such as tumor versus benign nodules) with 3 features, is it worth using 4, 5, or 1,000 features? This depends on whether the additional features provide additional discriminatory value.

A good feature is (1) discriminatory: significantly different for each class, (2) information rich: has a small variance/spread within each class, (3) easy to compute, and (4) statistically independent: not correlated with another feature in use. The last point that features should be statistically independent is important because correlated features are redundant and increase dimensionality without adding value. Each feature increases the dimensionality of the features space, which increases the complexity of the search and the need for additional samples, known as the “curse of dimensionality.” Thus, redundant and useless features unnecessarily add to the complexity. The dimensionality of the features and the complexity of the model can thus be viewed in light of Occam’s Razor, which states that, when in doubt, choose the simpler model. For example, Figure 3.14 shows two classes of points and three different models for separating those points. While the more convoluted curve is more accurate than the line, it also may be overfitting the data.

The best approach for reducing the dimensionality of the features while retaining the most significant ones is to use an exhaustive approach that considers all subsets of features and picks the best one. While this yields the best approach, it is computationally expensive, especially for large numbers of features. A method referred to as a top-down approach that is much faster but guar-
