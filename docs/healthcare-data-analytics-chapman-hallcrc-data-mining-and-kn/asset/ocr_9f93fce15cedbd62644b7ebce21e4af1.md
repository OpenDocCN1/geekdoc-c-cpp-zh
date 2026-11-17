![](bbox=[0.18, 0.06, 0.82, 0.36])

FIGURE 3.12: Schematic showing the components of an image registration problem.

# 3.5 Image Registration

Image registration is the task of aligning or bringing into spatial correspondence two different images or volumes. Image registration problems are encountered in the following types of applications among others:

+   - For motion correction or motion estimation, where two images contain the same anatomy but with some motion or deformation due to time difference between the two images.
+   - For multimodality registration, where two or more images represent different acquisition modalities for the same subject such as registering a CT image of a subject with an MRI image of the same subject. This is sometimes referred to as “Fusion.”
+   - For intersubject comparisons, where images from two different subjects are registered to establish a spatial correspondence between the two images.

Image registration is often a critical step in biomedical data analytics since any kind of quantitative comparisons or analytics between them rely on image features or measurements being extracted from relevant, meaningful regions of the image that correspond to the same desired anatomic region of interest. In a mathematical sense, image registration can be considered as the problem of finding a transformation that maps the second image (often referred to as the “moving image”) to a first image (referred to as the “fixed image”). Registration is treated as an optimization problem where we wish to find a transform that maps the moving image to the fixed image, yielding a transformed image that maximizes some similarity metric (or minimizes a distance metric) with respect to the original true fixed image. This is depicted in Figure 3.12. The following subsections describe some of the components of image registration and discuss some commonly used approaches. A more detailed description of image registration techniques can be found in [15, 25, 39].