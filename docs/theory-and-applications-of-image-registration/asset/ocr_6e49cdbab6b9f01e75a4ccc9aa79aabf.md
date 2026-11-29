![](bbox=[0.16, 0.06, 0.38, 0.23])

![](bbox=[0.45, 0.06, 0.67, 0.23])

![](bbox=[0.74, 0.06, 0.96, 0.23])

**Figure 8.6** (a) 100 points detected in the reference MR volume. (b) Starting from the test PET volume that was interactively aligned to the MR volume in Fig. 8.5a, test points are found corresponding to the 100 reference points by template matching using mutual information as the similarity measure. Homologous points found for the images in Fig. 8.5b are shown with the same color. (c) From among the 100 initial homologous points obtained by template matching, only 19 satisfy the rigidity constraint, which are then considered true homologous points and kept. Shown are the 3-D homologous points after being projected to the xy plane.

Some of the homologous points in Fig. 8.6b are not correct. From among 100 homologous points, only 19 satisfy the rigidity constraint with a 2-voxel error tolerance, as shown in Fig. 8.6c. Increasing the error tolerance will increase the number of homologous points, but that will increase inaccuracies among the obtained homologous points. The 19 homologous points are sufficient to find the rigid transformation parameters needed to register the images.

Spherical templates of radius 18 voxels are used in template matching. Increasing the template radius will increase the number of detected homologous points, but that will increase the computation time. If the images have nonlinear geometric differences, increasing template size may actually reduce the number of homologous points; therefore, template radius should be chosen taking into consideration correspondence speed, correspondence accuracy, and nonlinear geometric differences between the images. A training data set should make it possible to choose the appropriate template size for a class of images where the developed methodology will be used.

Methods for distinguishing correct homologous points from incorrect homologous points (outliers) are discussed next.

# **8.3.3  Finding Final Homologous Points from Coarse to Fine**

The initial homologous points obtained by matching image descriptors can contain outliers. To distinguish correct homologous points from the outliers, the geometric constraint holding between the images is used. Volumetric medical images are related globally by a rigid transformation, although local geometric differences may exist between the images.