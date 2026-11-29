![](bbox=[0.108, 0.111, 0.783, 0.256])

**Figure A.27** Finding an initial set of homologous points.

![](bbox=[0.108, 0.306, 0.783, 0.45])

**Figure A.28** Removing outliers by RANSAC using different geometric constraints.

affine constraint, and if the initial homologous points are obtained by matching the composite descriptors associated with the points, 19 inliers are obtained with the affine constraint. Calculation of histograms is much faster than calculation of composite descriptors, but generally fewer false homologous points are obtained by matching composite descriptors than by matching histograms.

The affine parameters obtained by removing the outliers may not be optimal. To remove the inaccurate homologous points, various robust estimators are provided. To refine the parameters of an affine transformation obtained by RANSAC, choose **Find affine parameters by** from the menu and then one of the robust estimators from the submenu (Fig. A.29). OLS, WLS, LMS, and LTS stand for ordinary least squares, weighted least squares, least median of squares, and least trimmed squares, respectively.

After finding the initial homologous points, rather than using the affine constraint, rigid or similarity constraint can also be used to remove the outliers. If one image is a translated and rotated version of another, rigid transformation can be used to register the images, and if the images have scale differences in addition to having translational and rotational differences, similarity transformation should be chosen to register the images. Outlier removal using rigid or similarity constraint is much faster than affine constraint. This is because point pairs are used by RANSAC to find the rigid and similarity transformation parameters, while point triples are needed to find the affine parameters.