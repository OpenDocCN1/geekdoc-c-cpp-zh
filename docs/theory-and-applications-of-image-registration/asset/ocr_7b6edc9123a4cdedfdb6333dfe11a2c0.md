Once the images are initially registered, the menus associated with the Reference Image and Test Image change to that shown in Fig. A.38b. To see if improvement to the initial registration is possible, choose **Using RANSAC find parameters of** from the menu and **rigid transformation, affine transformation, or homography transformation** from the submenu. In this particular example, no additional homologous lines are obtained by using affine or homography as both images show nadir views of a relatively small area captured from a high altitude.

If registration fails for a selected group size, the process may be repeated using a larger group size. For that, choose **Detect lines** from the menu again, choose a larger group size, and follow the procedure outlined above to find enough homologous lines to register the images.

To replace the reference image with a new image, choose **Load another image** from the menu associated with the Reference Image, and to replace the test image with a new image, choose the same from the menu associated with the Test Image. Finally, to exit the program, choose **Quit** from the menu associated with any of the windows.

The functions to determine the orientation of an image and the rotational difference between two images using vanishing points are included in the software accompanying Chapter 2. To determine the orientation of the image in memory from the dominant vanishing point in the image, choose **Find image orientation using** from the menu and then **vanishing point** from the submenu (Fig. A.41a). To determine the rotational difference between the image in memory and a new image, choose **Find rotational difference**

![](bbox=[0.11, 0.64, 0.85, 0.85])

Figure A.41. (a) Finding the orientation of the image in memory from its dominant vanishing point. (b) Finding the rotational difference between the image in memory and a new image using the orientations of the images obtained from their dominant vanishing points.