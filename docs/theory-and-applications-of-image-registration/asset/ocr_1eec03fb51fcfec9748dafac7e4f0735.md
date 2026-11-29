![](bbox=[0.1, 0.09, 0.9, 0.27])

![](bbox=[0.1, 0.3, 0.9, 0.42])

properties are used to detect them, the points will be rotation- and scale-invariant, representing ideal features for image registration.

This software implements a number of feature point detection methods, including (1) local extrema of central moments of order $p g=11$, (2) local maxima of a uniqueness measure, (3) local extrema of the LoG of an image, (4) local maxima of image entropy, (5) local maxima of Hu invariant moment $\phi_{z}$, (6) Harris corners, and (7) local maxima of the determinant of the Hessian matrix of $3 \times 3$ neighborhoods in an image.

A property is measured at each pixel using intensities/gradients within a circular neighborhood of a desired radius centered at the pixel. Points in an image where the property becomes locally minimum or maximum are detected and used as feature points. Among all the detected points, a desired number of the strongest points that are apart by at least the radius of the neighborhood are returned.

# A.2.2 Operations

To start the software, double-click **Chapter3.exe**. A file-selection window will appear on the screen. Select an image file name. The selected image file will be loaded into memory and displayed on screen. To select an operation of the software, put the cursor inside the image and press the right mouse button. If the loaded image is small enough to fit the screen, the menu shown in Fig. A.8a