purpose of image registration. Texture features such as Minkowski functionals [17] have been used for classification and detection tasks.

These examples demonstrate applications of carefully crafted features, with properties that are guaranteed by the feature design. Frequently, the design of such features is not feasible, since the most relevant elements of the data are not known a priori. In such cases, methods such as deep learning can reduce the burden of having to carefully design features and learn the most appropriate features for a given task from labeled data.

# ## 3.6.1 Object Features

In order to compute object features, a definition of an object must first be determined. Given a segmentation step such as those described earlier, the output is a set of foreground regions that are separated from the background. An algorithm such as connected components can be used to separate the foreground regions into individually labeled regions where each unique label indicates a unique object in the image.

Given individually segmented objects, a feature is a number that describes some aspect of an object. There are a large number of features that are defined in the literature, but they generally fall into the basic categories of shape, size, brightness, and texture. For example, in [10, 16] cells are classified into four phases of the cell life cycle using a number of extracted features followed by feature classification, and in [49] biologically relevant features are extracted that enable a range of feature studies based on these quantitative measures. We can use a function of one or more such features to model objects.

Table 3.1, adapted from [46], lists a number of common features and their mathematical definitions. In constructing features, it is convenient to first compute the image moments, which are particular averages of either binary objects (unweighted) or their pixel intensities (weighted). They are useful to describe objects and form the building blocks of many useful features of the objects. For example, they can be used to compute a variety of shape features such as volume and centroid, and they can also be used to compute the eigenvalues and eigenvectors of shapes, which can then be used to compute additional features such as eccentricity, elongation, and orientation.

```
M_{pq}(f) = \sum_{y=0}^{Y-1} \sum_{x=0}^{X-1} x^p y^q f(x,y) \quad (3.10)
```

where x and y are indices of the first and second dimensions of the function and f(x,y) is either a weighted (intensity) or unweighted (binary) image. For example, the volume (number of pixels or voxels) of an object can be computed as M_{00} when f(x,y) in Equation 3.10 is a binary image. And when f(x,y) represents the intensity image itself, M_{00} becomes the integrated intensity (sum of the intensities of an object). The mean of the intensity is simply the integrated intensity divided by the number of pixels, and other features of image intensity can also be easily computed such as standard deviation, min, max, median, and mode as well as features based on the intensity histogram.

The pixel locations of the object can be used to compute various bounding boxes as shown in Table 3.1. The bounding box is the smallest rectangle oriented along the x,y axes enclosing the object and is directly computed from the min and max locations of the image pixels. The oriented bounding box is the smallest rectangle (oriented along any direction) that encloses the shape. A brute force way to compute this would be to rotate the shape for a large number of angles and compute the angle that provides the smallest bounding box. But a much faster way is to use the eigenvectors and eigenvalues to compute the orientation of the object's major axis and then compute the bounding box along that axis.

Many other features, such as texture features, can be computed on objects and on full images, and new features continue to be designed and applied to problems in healthcare data analytics.