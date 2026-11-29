
measures defined above are actually consistency errors. The larger a consistency measure, the less accurate the registration is expected to be. As the number of images used in the measurement of the consistency measure increases, the smaller the likelihood will be that two incorrect or inaccurate registrations cancel out each other's effects and produce a low registration error. Therefore, as more images are used, the confidence level of the obtained consistency measure as an indicator of registration error will increase.

The points {$\mathbf{p}_i : i=1\ldots,n$} used to measure the consistency measure can be all image pixels/voxels in the overlap area of the images after registration, or they can be uniformly spaced points within the area of overlap of the images after registration. It is important for the points to be uniformly spaced to capture errors in all areas in the domain of registration. This is especially important when validating the accuracy of a nonrigid registration software where geometric difference between the images varies across the transformation domain.

## 9.6 Validation Using a Similarity/Distance Measure

It is clear then when two images are in perfect alignment, corresponding intensities in the images will be very dependent. The dependency computed by a similarity measure, however, depends on many factors. Perfectly registered images may produce a low similarity measure if one or both images are noisy, have intensity differences, or contain occluded regions; therefore, although a very high similarity measure can indicate an accurate registration, a low similarity measure may falsely indicate an incorrect or inaccurate registration.

When validating the accuracy of a registration software by a similarity measure, the process must be aided by an expert observer. The expert observer can classify a registration into (A) highly accurate, (B) accurate, (C) acceptable, and (D) unacceptable, and also find the highest and lowest similarity measures in each category. The percentage of registrations obtained under each category can then be used to characterize the accuracy of the software in a particular case.

Suppose the highest and lowest similarity measures in the four categories are $(A_h, A_l)$, $(B_h, B_l)$, $(C_h, C_l)$, and $(D_h, D_l)$. The highest and lowest similarity measures in each category can be used to determine the accuracy of a registration software on new images. For example, if an *accurate* registration is needed in an application, the obtained similarity must be equal to or higher than $B_h$. Note that if $B_l < C_h < C_l$, should be used instead of $B_h$ to avoid classifying a possible *acceptable* registration as an *accurate* one. *Therefore*, if the similarities within adjacent categories overlap, the lowest similarity in a category that uniquely identifies that category should be used to separate that category from the category below it.

If instead of a similarity measure a distance measure is needed, the inverse of the distance measure can be treated as the similarity measure and registration accuracy can be determined in the same manner described above.

Note that since a similarity or a distance measure is calculated after a registration, correspondence between pixels/voxels in the images will be known. Corresponding pixel/voxel intensities are needed to determine a similarity/distance measure; therefore, the same process can be used to validate both rigid and nonrigid registration software.

Among the similarity/distance measures widely used in the validation of image registration accuracy are Pearson correlation, Shannon mutual information, and sum of squared intensity differences [27, 28].

## 9.7 Further Reading

Quantitative evaluation of software performance measures has been an area of active research from very early in software engineering [29]. Quantitative evaluation is particularly important when critical decisions are to be made based on the results produced by the software [30]. This is certainly true when dealing with medical images where the outcome of a registration could mean the success or failure of a diagnosis or treatment.

Since human subject data is not always possible to obtain, instead of using images of actual humans to evaluate a new medical image registration software, images of phantom humans have been used. Phantoms of the brain [31, 32], pelvic [14, 19], and other human organs have been created and used in validation of registration software systems. A phantom makes available to the researcher unlimited access to a synthetic human body for investigation.

A number of studies [33, 34] have determined the accuracy of a registration software via cross-validation [35]. Cross-validation involves using a subset of the homologous points to find the transformation parameters while using the remaining homologous points to evaluate the accuracy of the obtained transformation.

Evaluation of a software that registers images to an atlas requires the ability to work with labeled images. An atlas usually contains segmented regions with labels identifying different parts of an organ or different organs in an image. Therefore, the evaluation of the software that registers images to an atlas requires the ability to compare segmented regions in two images. The degree of overlap between regions of the same label, the mean distance [36], and the Hausdorff distance between surfaces delimiting the same labeled regions have been used to measure registration accuracy [37]. Hausdorff distance is the maximum of minimum distances between two surfaces [38].

Gonçalves et al. [39] provide various measures for evaluating a registration accuracy using homologous points in the images after registration. They include:
- (1) the RMS distance between homologous points
- (2) the change in RMS distance when registering the images by leaving out one homologous pair
- (3) the pair and repeating the same by leaving out other homologous pairs
- (3) the number of homologous points that are farther than a threshold distance
- (4) the distribution of the homologous distances
- (5) a scatter measure of the homologous distances.

## References

- 1 K. Pathak, D. Bornmann, J. Elseberg, N. Vassekus, A. Birk, and A. Nüchter, Evaluation of the robustness of planar-patches based 3D-registration using marker-based ground-truth in an outdoor urban scenario, in *IEEE/RSJ International Conference on Intelligent Robots and Systems*, 5725–5730, 2010.

- 2 L. Barnden, R. Kwiatek, Y. Lau, B. Hutton, L. Thurhfell, K. Pilem, and C. Rowe, Validation of fully automatic brain SPET to MR co-registration, *European Journal of Nuclear Medicine*, 27*(2):147–154, 2000.

- 3 A. A. Pawiro, P. Markely, F. Pernelu, et al., Validation for 2D/3D registration I. a new gold standard data set, *Medical Physics, 38*(3):1481–1490, 2011.

- 4 J. West, M. Fitzpatrick, M. Y. Wang, et al., Comparison and evaluation of retrospective intermodality image registration techniques, *Journal of Computer Assisted Tomography, 21*:554–566, 1997.

- 5 Y.-Y. Chou and O. Škinjar, Ground truth data for validation of nonrigid image registration algorithms, in *International Symposium on Biomedical Imaging: Nano to Macro, vol. 1*, 716–719, 2004.

- 6 F. J. P. Richard, P. R. Bakić, and A. D. A. Maidment, Mammograph registration: a phantom-based evaluation of compressed Breast Thickness variation effects, *IEEE Transactions on Medical Imaging, 25*(2):188–197, 2006.

- 7 J. A. Schnabel, C. Tanner, A. D. Castellano-Smith, et al., Validation of non-rigid image registration using finite-element methods: application to breast MR images, *IEEE Transactions on Medical Imaging, 22*(2):238–247, 2003.

- 8 S. J. Keibel, J. Ashburner, J.-B. Poline, and K. J. Friston, MRI and PET coregistration–a cross validation of statistical parametric mapping and automated image registration, *Neuroimage, 5*:271–279, 1997.

- 9 A. Gholipour, N. Kehtarnavaz, R. W. Briggs, et al., Validation of non-rigid registration between functional and anatomic magnetic resonance brain images, *IEEE Transactions on Biomedical Engineering, 55*(2):563–571, 2008.

- 10 J. M. Fitzpatrick, Fiducial registration error and target registration error are uncorrelated, in *Proceedings of SPIE, Medical Imaging: Visualization, Image-Guided Procedures, and Modeling, vol. 7261*, 2009.
