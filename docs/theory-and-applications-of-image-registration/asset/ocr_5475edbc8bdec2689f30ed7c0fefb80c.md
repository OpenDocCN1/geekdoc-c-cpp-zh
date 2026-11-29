these parameters are, the more tolerant the algorithm will be to noise among the lines.

Parameter $q$ itself depends on parameters $d\hat{q}$ and $d\hat{b}$. If the lines are noisy and a larger $d\hat{q}$ is needed to make the process more tolerant to noise, a larger $q$ should be taken. This is because a larger value for $d\hat{q}$ and $d\hat{b}$ will require a larger area on the Gaussian sphere to be mapped to the image space, creating a larger quadrilateral that covers more lines in the image space.

# 6.6.5 Measuring the Accuracy of Detected Vanishing Points

It is important that a detected vanishing point represents a true vanishing point. It is also important that the lines associated with a vanishing point truly belong to that vanishing point. When the endpoints of a line contain up to a pixel positional error, a vanishing point detected within the image domain can be displaced by a few to several pixels from its true position depending on the image size. Some lines that truly belong to a distant vanishing point could pass hundreds of pixels away from the vanishing point due to digital noise and inaccuracy in line detection.

To determine the accuracy of detected vanishing points, consider the images in Fig. 6.7 with the red lines showing the lines from which the vanishing points must be detected. Suppose a vanishing point detector has found one vanishing point in the image, as shown in Fig. 6.8a as a red dot near the top of the image. The lines contributing to the vanishing point are shown in red, while the remaining lines are shown in black.

![](bbox=[0.1, 0.58, 0.7, 0.83])

Figure 6.7 An image of a bicycle path and walkway. This image is courtesy of Image Registration and Fusion Systems. Lines detected in the image are also shown.