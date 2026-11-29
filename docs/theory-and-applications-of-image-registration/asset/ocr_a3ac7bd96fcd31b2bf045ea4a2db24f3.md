![](bbox=[0.1, 0.11, 0.85, 0.36])

Figure 3.13 (a and b) The 50 strongest Hessian corners detected in images (a) and (b) in Fig. 3.5. Points in yellow show the homologous points.

of standard deviation σ = 1.5 pixels and then the second-derivative intensities are calculated. Overall, 851 points are detected in image (a) and 861 points are detected in image (b). Points representing the highest 50 values of “Det” in each image are shown in Fig. 3.13. There are 14 points (shown in yellow) in the images that represent the same scene points.

The computational complexity of point detection by the Hessian matrix for an image of size M × N is on the order of MNn^2 multiplication, where n = 6σ + 1, and σ is the standard deviation of the Gaussian filter used to smooth the image before calculating its second derivatives.

# 3.4 Performance Evaluation

Performance measures important in a feature point detector are *repeatability*, *positional accuracy*, and *speed*. Repeatability measures the ability of a method in detecting the same scene points in images taken under different lighting conditions and/or different camera vantage points of a scene. A highly repeatable method is one that detects the same scene points in different images of the scene.

Positional accuracy relates to the localization error of detected points. Measurement of accuracy requires knowledge about true positions of detected points. This is usually not available. If points detected in the images result in an accurate registration, detected points are considered accurate. Otherwise, at least some of the points are not accurately localized. To determine the accuracy of a feature point detector, a reference image is transformed with a known transformation to obtain a test image. Feature points are then detected