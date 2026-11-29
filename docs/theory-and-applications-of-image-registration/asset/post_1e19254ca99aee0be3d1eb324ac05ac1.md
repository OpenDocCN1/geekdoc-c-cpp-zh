
![](img/0903b744ebe6a3b6d2870cd9c53b3abc_260_0.png)

(a)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_260_1.png)

(b)

Figure 6.10 (a) In an aerial image of the O’Hare International Airport four vanishing points are detected by Algorithm 6.4. This image is courtesy of Google Maps. (b) Orthogonal vanishing points detected in the image of a high-rise building and its surroundings by Algorithm 6.4. This image is courtesy of Image Registration and Fusion Systems. Lines belonging to a vanishing point are shown in the same color. Line assignment accuracy in (a) is 0.96, while that in (b) is 0.93.

This image is 0.96. Three orthogonal vanishing points are obtained in image (b). The lines contributing to the three vanishing points are shown in red, green, and blue. Line assignment accuracy in this image is 0.93.

### 6.6.6 Discussion

Our focus in this chapter is on registering images of a flat scene using a global transformation model; therefore, we are not concerned with orthogonal vanishing points. When two images are to be registered by a composite of local transformation models, then orthogonal vanishing points may be useful in identifying homologous neighborhoods in images.

The main objective in vanishing point detection is to subdivide lines in an image into small groups so that matching can be performed between small groups of lines. Consider the lines in images (a) and (b) in Fig. 6.2. By grouping the lines according to their vanishing points, the groups shown in Fig. 6.11 are obtained. Lines in the same group are painted with the same color. Red, green, and blue show progressively smaller groups. For these images, due to considerable overlap between them, homologous lines belong to homologous groups when groups are numbered according to their sizes.

As the area of overlap between two images of a scene decreases in size, the likelihood that lines in group i in one image appear in group i - 1 or in group i + 1 in another image increases. For that reason, if the correspondence to a line in group i in the reference image is not found in group i in the test image, it is possible that the corresponding line appears in group $i-1$ or in group $i+1$ in the test image.

To determine the rigid transformation between two images, minimum two homologous lines are required. Since the two lines selected in each image cannot be parallel and lines in a group are either parallel or nearly parallel, the two lines selected from an image should be selected from different groups. Therefore, if lines are selected from groups $i_r$ and $i_r$ in the reference image, first an attempt is made to match them to lines in groups $i_t$ and $i_t$ in the test image. If a winning hypothesis is not obtained after the required number of iterations, lines in adjacent groups in the test image are tested against the lines in the reference image.

The two largest groups in images (a) and (b) in Fig. 6.11 correspond to each other. By taking the first random line from the largest group in each image and taking the second random line from the second largest group in each image, assuming the two lines correspond, determining the rigid transformation parameters, and finding the number of other lines in the images that correspond according to Algorithm 6.1c, the homologous lines shown in Fig. 6.12 are obtained.

The number of iterations required to find a homologous line pair in the images from which the rigid transformation parameters can be calculated with a sufficient confidence is given in Eq. (6.54). When $n = 25$, up to 11,511 iterations are needed to find a winning hypothesis with 0.99 probability. By grouping the lines, $n$ decreases. Therefore, if the number of lines in each group reduces to 10, the number of iterations required to obtaining a

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_262_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_262_1.png)

(a)

(b)

Figure 6.12 (a and b) The homologous lines obtained by RANSAC when matching lines in the two largest groups (red and green) in Fig. 6.11 a and b. Homologous lines are shown in the same color.

winning hypothesis reduces to 1840. This is considerably lower than the 11,511 iterations required when n = 25.

To register two images by an affine transformation, the correspondence between three lines in the images must be found. The number of iterations required to find three homologous lines in two images with probability p is

```
$$t_{m}=\frac{\log(1-p)}{\log \left(1-\frac{1}{8w}\right)},\tag{6.72}$$
```

By grouping lines in an image and assuming there are n = 10 lines in a group, we find that $t_m$ = 36,839 iterations are required for the registration to succeed with probability p = 0.99. This is a very large number of iterations, making RANSAC impractical. For the process to be practical when using affine or homography, either the number of lines in each group should be further reduced or an initial set of homologous lines in the images must be determined.

When the images to be registered have about the same scale and the view-angle difference between the images is not large, an initial correspondence can be established between lines in the images using the rigid transformation model. Images that are related by an affine transformation can be registered locally by a rigid transformation when allowing a larger error tolerance in registration. The homologous lines obtained via a rigid transformation can then be used to find affine parameters to register the images more accurately.

The obtained affine transformation can be used to find more homologous lines, and the process of finding the affine parameters from homologous lines and determining more homologous lines from the newly obtained affine transformation can be repeated until no additional homologous lines can be found.

If the images truly register by a homography, from the homologous lines obtained by an affine transformation, the parameters of a homography are determined, and again, the process of finding homologous lines and refining the homography parameters is repeated until a maximum is reached in the number of homologous lines.

An example demonstrating this process is given in Fig. 6.13. Images (a) and (b) are of dimensions 507 × 499 and 423 × 361 and show different views of a quilt artwork hanging on a wall. The images ideally register with a homography transformation due to view-angle difference between the images. Starting with a rigid transformation, RANSAC finds 15 initial homologous lines as shown in Fig. 6.13c and d. Homologous lines are shown with the same color. Registration of the images using the rigid transformation obtained by RANSAC is shown in the overlaid image in Fig. 6.13e. The overlaid image is created by taking the red band of the transformed test image and the green and blue bands of the reference image. In areas where the images register well, the original color of the quilt is reproduced. In areas where the images do not register well, double images are obtained. The light blue border areas in the overlaid image show areas in the reference image that are out of view in the test image.

Generating hypotheses using the 15 initial homologous lines obtained under rigid transformation and verifying each hypothesis using all lines in the images, 18 homologous lines are obtained as shown in (f) and (g), producing the registration shown in (h). The rigid transformation model cannot register the images well due to the view-angle difference between the images.

Using the 18 initial homologous lines obtained by rigid transformation in RANSAC again, but this time using affine transformation, the number of homologous lines increases from 18 to 43, as shown in (i) and (j), with the resultant registration shown in (k).

Using the 43 homologous lines obtained under the affine transformation in RANSAC again, this time using the homography transformation, the number of homologous lines increases to 44 as shown in (l) and (m) and produces the registration shown in (n). Root-mean-squared error (RMSE) in the registration results depicted in (e), (h), (k), and (n) are 2.78, 1.74, 1.31, and 0.53 pixels, respectively. Although the number of homologous lines did not increase much from affine to homography, the registration error decreased considerably. This shows that homography is a better transformation model than affine or rigid when registering these images.

Assuming $n_r$ homologous lines are obtained in the images, registration RMSE is calculated using the following formula:

```
RMSE = $$\sqrt{\frac{1}{2n_r} \sum_{c=1}^{n_r} (d_{1,i}^{2} + d_{2,i}^{2})}, \quad (6.73)$$
```
