Consider the reflectance and infrared images in Fig. 5.16a and b. Fifty points are detected in the reflectance image and the points are located in the infrared image by template matching using mutual information as the similarity measure. Twenty-four of the points in the reflectance image appear in the infrared image as shown in Fig. 5.16c and d.

Registration of the images by an affine transformation with the parameters determined by the OLS estimator is depicted in Fig. 5.16e, and registration of the images using the same homologous points with parameters determined by the LMS estimator is depicted in Fig. 5.16f. The mutual information between registered images within their overlap areas is 0.298 when using OLS and is 0.292 when using LMS. In this case, because OLS uses all homologous points to find the affine parameters, it produces a slightly better registration compared to LMS, which uses only half of the homologous points. Visually, the two registrations are indistinguishable.

If the images from which the points are obtained are not available, but the true homologous points are known, the results obtained by a correspondence algorithm can be compared to known homologous points to measure the accuracy of the algorithm.

Suppose $N$ points are available in the reference image, of which $M\leq N$ also appear in the test image; therefore, the number of true homologous points is $M$. Suppose a correspondence algorithm finds $N_{1}$ homologous points, of which $M_{1}$ are correct and the remaining $M_{2}=N_{1}-M_{1}$ are incorrect; therefore, the number of true positives is $TP=M_{1}$ and the number of false positives is $FP=M_{2}$. This shows that the number of homologous points missed, or the false negative is $FN=M-M_{1}$. The number of points in the reference image without a correspondence in the test image is $N-M$, and considering that $FP=M_{2}$, the number of true negatives will be $TN=N-M-M_{2}$. These measures are shown in the confusion matrix in Fig. 5.17.

Some of the performance measures of the correspondence algorithm are

TPR = TP/(TP + FN) = $M_{1}$/M, (5.131)

FNR = FN/(TP + FN) = $(M-M_{1})$/M, (5.132)

FPR = FP/(FP + TN) = $M_{2}$/, $(N-M-M_{2})$ = $M_{2}$/, $(N-M)$, (5.133)

TNR = TN/(FP + TN) = $(N-M-M_{2})$, $(N-M)$, (5.134)

ACC = $(TP + TN), (TP + FN + FP + TN)$ = $(M_{1}+N-M-M_{2})$/N. (5.135)

For example, if $N=50$ points are available in the reference image, of which 30 also appear in the test image, then $M=30$. If an algorithm finds 25 homologous points, of which 20 are correct and 5 are incorrect, then $M_{1}=20$