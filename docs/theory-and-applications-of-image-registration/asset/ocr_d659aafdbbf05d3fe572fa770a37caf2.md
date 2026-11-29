the orientation of the line is the angle normal to the line makes with the x-axis.

Although a line in an image is actually a line segment, but because noise and various image degradations can displace the endpoints of a line segment, the endpoints of a line segment are usually not used in image registration; only its position and orientation are used. The orientation of a line can vary between 0 and 2π. Therefore, the tip and the tail of a line are distinct points. Direction is assigned to a line in such a way that when moving from the tail to the tip, the right side of the line is brighter than its left side.

This software implements eight different line detection methods. Methods 1 and 2 are based on the Hough transform. While method 1 works with the polar equation of lines, method 2 works with the slope and y-intercept equation of lines. Method 3 is a RANSAC-based line detector that works with the parametric equation of lines. Method 4 detects edges and clusters them according to their gradient magnitudes and directions and uses points in a cluster to form a line. Method 5 detects edges in an image and finds linear segments along the edges, and method 6 fits a parametric curve to each edge contour and partitions the curve into linear segments using curvatures along the curve. Methods 7 and 8 are two versions of a region subdivision method that segment an image into regions of similar gradient directions and fits a line to high gradient pixels in each region. Method 8 is a fast version of the region subdivision method and is due to Grompone von Gioi et al. [3].

# ### A.3.2 Operations

To start the line detection software, double-click **Chapter4.exe**. A file-selection window will appear. Select an image filename. The selected image file will be loaded into memory and displayed on screen. To choose an operation of the software, move the cursor inside the image and press the right mouse button. The menu shown in Fig. A.14 will appear.

To select a line detector, choose **Detect lines by** from the menu and then the desired method from the submenu (Fig. A.15).

The software will detect directed lines in the image with the selected method and display the lines within the image. Figure A.16 shows lines detected in an image by (a) the Hough transform using polar equation of lines, (b) Hough transform using slope and y-intercept equation of lines, (c) RANSAC using parametric equation of lines, (d) clustering, (e) edge tracing, (f) curve fitting, (g) region subdivision, and (h) fast region subdivision methods.

Figure A.14 Contents of the menu after loading an image into memory.

![](bbox=[0.62, 0.75, 0.88, 0.84])