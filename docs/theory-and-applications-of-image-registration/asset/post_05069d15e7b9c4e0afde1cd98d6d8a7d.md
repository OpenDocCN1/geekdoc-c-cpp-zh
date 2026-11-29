
related by a rigid transformation. Then, correspondence is established between lines in the images at high resolution using a rigid, affine, or homography transformation.

Both automatic and interactive methods are provided. The automatic method first detects lines in the images and then finds the correspondence between the lines. Correspondence is established between the lines using the rigidity constraint. Then, by relaxing the constraint to affine and then to homography, correspondence is established between lines in the images at high resolution. In the interactive method, the user detects lines in the images, finds correspondence between the lines with the desired transformation model, and registers the images with the obtained transformation.

### A.5.2 Operations

To start the software, double-click Chapter6.exe. A file-selection window will open. First, select the reference image filename and then the test image filename. The selected images will be loaded into memory and displayed on the screen. To select an operation of the software, move the cursor inside one of the image windows and press the right mouse button. The menu shown in Fig. A.30a will appear.

To register the images automatically, choose Register images automatically from the menu. The software will find homologous lines in the images and display the homologous lines with the same color. It also finds the parameters of the rigid, affine, or homography capable of finding the most homologous lines in the images. It then registers the images with the obtained transformation. An example is given in Fig. A.31. Images (a) and (b) show the homologous lines obtained in the images, and image (c) shows registration of the images with the obtained homologous lines. Homologous lines in the images are shown with the same color. The red band in image (c) shows the red band of the resampled test image and the green and blue bands in image (c) show the respective bands

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_466_0.png)

Figure A.30 (a) The menu appearing in the Reference Image and Test Image after loading two images into memory. (b) The menu appearing in the images after registering the images.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_1.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_2.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_3.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_4.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_467_5.png)

Figure A.31 (a) Reference and (b) test images with 47 homologous lines found in the images. The original images are courtesy of NOAA and show images before and after the Hurricane Sandy disaster. Homologous lines are shown with the same color. (c) Fusion, (d) overlaid, (e) absolute difference, and (f) checkered displays of the registered images.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_468_0.png)

Figure A.32 The menu associated with the Overlay View.

in the reference image. This fused image enhances changes in the scene that have occurred in the scene between the times the images are obtained. Regions in red or light blue in the fused image show the changes.

To show the registered images in different forms, place the cursor inside the Overlay View and press the right mouse button. The menu shown in Fig. A.32 will appear. Choose one of the options shown. Choosing **Display overlaid** produces image (d), choosing **Display difference** produces image (e), and choosing **Display checkered** produces image (f) in Fig. A.31. To overlay reference region boundaries over the test image, choose **Overlay boundaries** from the menu. Any of the displayed images can be saved by choosing **Save displayed image** from the menu (Fig. A.32).

In addition to evaluating the quality of registration by visual examination of the various display options, it is possible to measure registration accuracy. First, choose **Evaluate registration using** from the menu and then either **Correlation coefficient** or **Mutual information** from the submenu. The similarity between overlapping areas in the images after registration will be determined with the selected similarity measure and displayed within the command window. The higher the similarity measure, the higher is expected to be the registration accuracy.

To save the obtained homologous lines, choose **Save homologous lines** from the menu (Fig. A.30b). A file-selection window will appear. Provide a filename with extension .txt to save the coordinates of the endpoints of the lines in ASCII form. Along with the coordinates of homologous lines, the parameters of the obtained transformation will be saved. To read the contents of a saved file later, first load the two images into memory and then choose **Load homologous lines** from the menu (Fig. A.30a). This will restore the state of the software to the point the homologous lines were saved.

To find homologous lines in the images and register the images interactively, first specify the minimum length of the lines to be detected. To avoid detection of very short line segments, specify the desired minimum line length by

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_469_0.png)

Figure A.33 (a) Specifying the minimum line length in line detection. (b) Specifying the line detection method.

choosing **Set minimum line length to** from the menu and then one of the numbers in the submenu as shown in Fig. A.33a. The default minimum line length is 16 pixels.

To detect lines in the images, choose **Detect lines** from the menu and then either **by contour tracing** or **in multiresolution** from the submenu (Fig. A.33b). The former method finds lines in the images by finding image edges, tracing the edge contours, and extracting straight segments within the contours. An example is given in images (a) and (b) in Fig. A.34. The latter method uses the same line detection method but finds the lines at various resolutions. An example is given in images (c) and (d) in Fig. A.34. Lines in different resolutions are shown with different colors. Lines detected in the same resolution in images (c) and (d) are shown with the same color.

To speed up the computation of homologous lines, the number of lines detected in each image is reduced. To reduce the number of lines detected by contour tracing, the lines are grouped according to the vanishing points they belong to. This is achieved by choosing **Group lines** from the menu (Fig. A.33). The grouping for images (a) and (b) in Fig. A.34 are, respectively, shown in images (a) and (b) in Fig. A.35. Lines in different groups are shown with different colors. Lines in the same group in the images are shown with the same color. To further reduce the number of lines in a group, a required maximum value is specified. To specify the maximum number of lines in a group, choose **Reduce group size to** from the menu and then the required number from the displayed list (Fig. A.36). This will remove the shorter line segments in a group, ensuring that the number of lines in a group does not exceed the required maximum. For example, by requiring a maximum of 10 lines per a group, the lines detected in images (a) and (b) in Fig. A.35 are reduced to the lines shown in images (c) and (d) in the same figure.

Many of the lines in images (c) and (d) in Fig. A.34 are obtained by processing the images in different resolutions. Some of the same lines are detected in different resolutions and so are redundant. If the same line is detected more than once, only the line detected at the lowest resolution is kept and lines at higher resolutions are removed. Removal of redundant lines in images

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_470_0.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_470_1.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_470_2.png)

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_470_3.png)

Figure A.34 (a and b) Lines detected by contour tracing. (c and d) Lines detected in multiresolution. Lines appearing in the same resolution in the images are shown with the same color.

(c) and (d) in Fig. A.34 in this manner produces the lines shown in images (a) and (b) in Fig. A.37. The number of lines detected in an image can be further reduced by discarding the shorter segments in each group. This is again achieved by choosing Reduce group size to from the menu and then the desired number from the submenu (Fig. A.36). The lines in (c) and (d) in Fig. A.37 are obtained by limiting the number of lines in each group to 10.

The next step in the registration process is to find homologous lines in the image. This can be achieved by choosing Find rigidly related initial homologous lines from the menu (Fig. A.38a). Using the lines in (c) and (d) in Fig. A.34, the registration shown in Fig. A.39a is obtained from the 42 homologous lines in Fig. A.40a and b, while if using the lines shown in (c) and (d) in Fig. A.37, the registration shown in Fig. A.39b is obtained from 31 homologous lines shown in
