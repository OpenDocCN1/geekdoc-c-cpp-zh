
![](img/0903b744ebe6a3b6d2870cd9c53b3abc_338_0.png)

domain. Therefore, volume spline is useful when the homologous points are accurate. Due to its monotonically decreasing weight functions, the weighted rigid transformation is preferred to volume spline when homologous points contain inaccuracies.

Using the CT images shown in Fig. 8.7a, the same homologous points used by volume spline, and using the rigid transformations obtained at homologous blocks, the weighted rigid transformation registered the images as shown in Fig. 8.8a. This result is slightly better than the result obtained by volume spline (Fig. 8.7b). Subdividing the reference image (the approximation domain) into $2 \times 2 \times 4$ blocks produced the registration shown in Fig. 8.8b. Similar results are obtained by the two subdivisions.

## 8.4.3 Computing the Overall Transformation

To register a test image to a reference image, there may be a need to carry out a sequence of transformations on each image before registering the images. Repeated transformation and resampling degrades the quality of the resampled image that is ultimately produced to register with the reference image. To avoid the unnecessary degradations, there is a need to obtain the final resampled test image from a single transformation that relates the original reference image to the original test image.

In medical applications, it is important to resample a provided test image to the geometry and resolution of the provided reference image. The reference image can be an atlas with all voxels labeled, showing the organ or tissue type

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_339_0.png)

Figure 8.9 The sequence of transformations involved in resampling a provided test image to the geometry and resolution of a provided reference image.

each voxel belongs to. By resampling a test image to the reference image, labels of the reference can be transferred to voxels in the test image, finding the organ or tissue each voxel in the test image belongs to.

Given reference image I_R and test image I_S (Fig. 8.9), there is a need to first make the images isotropic so they have cubic voxels of the same size. Suppose transformation R resamples the provided reference image I_R into isotropic image I_{R1}, and transformation S resamples test image I_S into isotropic image I_{S1} with voxels similar to those of image I_R. Transformations R and S represent the diagonal matrices shown by Eqs (8.1) and (8.3). Therefore, the relation between homologous points in images I_{R1} and I_R can be written as

p_2 = R p_1,    (8.48)

where p_2 is the point in I_{R1} corresponding to point p_1 in I_R (Fig. 8.9). Similarly, the relation between homologous points in images I_{S1} and I_S can be written as

q_2 = S q_1,    (8.49)

where q_2 is the point in I_{S1} corresponding to point q_1 in image I_S.

After making the reference and test images isotropic with cubic voxels of the same size, suppose the user interactively translates and rotates test image I_S to bring it closer to reference image I_R. Let us denote image I_S after this rigid transformation by I_{S2}. Denoting this rigid transformation by S_1, the relation between homologous points in images I_{S1} and I_{S2} can be written as

q_3 = S_1 q_2,    (8.50)

where q_3 is the point in I_{S2} corresponding to point q_2 in I_{S1}. Substituting q_2 from Eq. (8.49) into Eq. (8.50), we obtain the relation between homologous points in images I_{S2} and I_S:

q_3 = S_1 S q_1,    (8.51)

Finally, suppose transformation T is found to relate reference image I_{R1} to test image I_{S2}:

q_3 = T p_2,    (8.52)

where **q_3** is the point in test image I_S corresponding to point **p_2** in reference image I_R. This transformation T can be rigid or nonrigid. Substituting **p_2** from Eq. (8.48) into Eq. (8.51), we obtain

**q_3** = TR**p_1**,                                                                                       (8.53)

Since the left-hand sides of Eqs. (8.51) and (8.53) are equal, their right-hand sides should also be equal. Therefore,

S_1 S**q_1** = TR**p_1**,                                                                                     (8.54)

from which we find

**q_1** = S^{-1} S_1^{-1} TR**p_1**,                                                                (8.55)

Equation (8.55) relates point **p_1** in the original (tomographic) reference image to the homologous point **q_1** in the original (tomographic) test image. The transformation defined by Eq. (8.55) makes it possible to directly resample the given nonisotropic tomographic test image to the geometry and resolution of the nonisotropic tomographic reference image.

To create the resampled test image, the original reference image is scanned, and for each point **p_1** in that image, the homologous point **q_1** is found in the original test image using Eq. (8.55). The intensity at **q_1** in the test image is then read and saved at **p_1** in the resampled image. The created resampled test image will have the geometry of the original reference image and the intensities of the original test image, spatially aligning the test image to the reference image.

Equation (8.55) makes it possible to avoid resampling reference image I_R to I_Rs and resampling test image I_S to I_S3, then to I_Rs, and finally to I_Rs. Each resampling step introduces digital errors to the process that can accumulate and noticeably reduce the quality of the created resampled image.

Note that if transformation T in Eq. (8.55) is a rigid transformation, it will be a 4 × 4 matrix so that S^{-1} S_1^{-1} TR will be a 4 × 4 transformation matrix. If T is a nonrigid transformation, for each point **p_1** in the original reference image, the location of the same point in image I_Rs is obtained from R**p_1**. Suppose this point is denoted by **p_2**. Then, the point corresponding to **p_2** is found in image I_S from T(**p_2**). This involves substituting the coordinates of point **p_2** into the three components of the volume spline, weighted rigid, or any other transformation that is used, and finding the coordinates of the homologous point in image I_S. Let us denote the location of the point in I_S by **q_3**. Finally, the location of the point in the original test image corresponding to point **q_3** in I_S is obtained from S^{-1} S_1^{-1} **q_3**. Note that although multiple transformations are performed to get from **p_1** to **q_1**, only one resampling is performed at the end, minimizing degradation in the quality of the created resampled image.

## 8.5 Performance Evaluation

The key performance measures in a registration software are accuracy, reliability, and speed. Methods to determine these performance measures in volumetric image registration are described next.

### 8.5.1 Accuracy

Although measurement of the true accuracy of a registration method requires comparison of results obtained by the method with a gold standard, an estimation to the true accuracy is possible by various computational means without a gold standard. If the images are in the same modality, when the images are registered accurately, intensities of corresponding voxels in the images will correlate more than when the images are poorly registered. If the images are in different modalities, when the images are accurately registered, intensities of corresponding voxels in the images will depend on each other more than when the images are poorly registered. This dependency can be linear or nonlinear.

Treating intensities of corresponding voxels in registered images as two arrays of numbers, when the images are in the same modality, the quality of registration can be measured by the similarity between the two arrays using the Pearson correlation [16], also known as correlation coefficient. If the images are in different modalities, Shannon's mutual information [17, 18] can be used to measure the quality of registration. Alternatively, the dissimilarity or the distance between the two arrays can be measured by the normalized Euclidean distance if the images are in the same modality, and by Shannon's joint entropy [18, 19] if the images are in different modalities.

For example, in Fig. 8.7, the correlation coefficient between the images before and after registration are 0.74 and 0.86, respectively, while the normalized Euclidean distance between the images before and after registration are 58.20 and 42.90, respectively. Note that correlation coefficients fall between –1 and 1, and the closer the value is to 1, the more similar the two arrays are, showing a better registration. Normalized Euclidean distance is the Euclidean distance [20] between two arrays of numbers when divided by the dimension of the arrays. This value will be between 0 and 255 if intensities in the images vary between 0 and 255, and the closer the measure is to 0, the better the registration will be.

The quality of the registration cases shown in Fig. 8.8a and b when measured by the correlation coefficient are 0.85 and 0.86, respectively, and when measured by the normalized Euclidean distance are 43.57 and 43.39.

An example of multimodality volume registration is given in Fig. 8.10. The images in Fig. 8.10a have cubic voxels of side 1.5 mm and are courtesy of Kettering Medical Center. One hundred points are detected in the MR image, and
