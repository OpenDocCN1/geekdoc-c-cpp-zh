![](bbox=[0.133, 0.114, 0.883, 0.378])

Figure 8.7 (a) Multitemporal whole-body CT images with cubic voxels of side 3 mm. These images are courtesy of Kettering Medical Center. The reference image is shown in light blue (combination of green and blue) and the test image is shown in red. (b) Registration of the images by volume spline. Well-registered areas appear in gray, while misregistered areas appear in red or light blue.

correlation coefficient as the similarity measure. Some of the homologous points obtained by template matching are incorrect.

From among the 100 initial homologous points, 64 pass the rigidity test using rigidity tolerance ε = 0.1 and distance tolerance d = 1 voxel by Algorithm 8.2. Next, the original reference image with cubic voxels of side 3 mm is subdivided into 1 × 2 × 3 equal blocks, and using the rigid transformation obtained at lower resolutions, homologous blocks are identified in the test image and homologous points are found within corresponding blocks by RANSAC.

Overall 53 homologous points as shown in the upper-right window in Fig. 8.7b are obtained by this method. Registration of the images by a volume spline of rigidity d² = 0 with its parameters determined from the 53 homologous points by the least-squares method is shown in Fig. 8.7b. The three orthogonal cross sections of the registered images are displayed. Some misregistration can be observed due to the lack of sufficient homologous points in areas with sharp local geometric differences.

# ### 8.4.2 Weighted Rigid Transformation

This transformation involves subdividing the reference image into blocks, finding the corresponding blocks in the test image, finding a rigid transformation to relate corresponding blocks in the images, and creating a transformation that is a weighted sum of the local rigid transformations. If corresponding