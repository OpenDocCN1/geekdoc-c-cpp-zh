image will be rotated to the orientation of the reference image and displayed on screen. Also, the rotational difference between the images will be printed to the command window. Determination of the orientation of an image and the rotational difference between two images using vanishing points is discussed in Section A.5.

# A.4 Chapter 5: Finding Homologous Points

# A.4.1 Introduction

The most important step in image registration is the determination of a set of homologous points in the images. To find a sufficient number of homologous points in the images, many of the same feature points must be detected in the images. This requires that the images be in the same modality. Given two same-modality images of a planar scene, correspondence is established between feature points in the images in three steps. First, a set of feature points is detected in each image. Then, using information about the neighborhoods of the points, a set of initial homologous points are identified in the images. Finally, the incorrect homologous points are removed by an outlier removal process.

It is assumed that the scene appearing in the images is flat so that the geometries of the images can be related by a rigid, similarity, affine, or homography transformation. Only those initial homologous points that satisfy one of these constraints are retained and the rest are considered outliers and removed.

# A.4.2 Operations

To start the software, double-click **Chapter5.exe**. A file-selection window will appear. First, select an image to be used as the reference and then select an image to be used as the test. The selected images will be displayed on the screen. Image registration involves transforming the geometry of the test image so it resembles the geometry of the reference image.

To select an operation of the software, move the cursor inside the Reference Image or the Test Image and press the right mouse button. One of the menus shown in Fig. A.20 will appear depending on whether the cursor is inside the Reference Image or the Test Image.

To register the images automatically, choose **Register images automatically** from either of the menus. This will select 50 feature points (Harris corners) in each image, find initial correspondence between the points using rotation-invariant composite descriptors, remove the outliers by RANSAC using the affine constraint, and find the affine transformation parameters to register the images using the least median of squares (LMS) estimator. Finally, it will resample the test image to the geometry of the reference image, overlay