![](bbox=[0.133, 0.111, 0.808, 0.3])

Figure A.29 Choosing a robust estimator to find the parameters of an affine transformation from the coordinates of homologous points in the images.

It takes a larger number of iterations to hit three random homologous points, all of which are correct, than hitting two random homologous points, both of which are correct. If angles are not preserved from one image to another but parallelism is preserved, affine must be chosen because rigid and similarity constraints cannot identify and remove outliers in such images.

To load a new reference image, choose **Load another image** from the menu associated with the Reference Image, and to load a new test image, choose the same from the menu associated with the Test Image. This will reset all detected feature points, homologous points, and the transformation parameters, allowing registration of the images from the beginning. To exit the program, choose **Quit** from the menu associated with any of the windows.

# ## A.5 Chapter 6: Finding Homologous Lines

# ### A.5.1 Introduction

When lines are used as features, homologous lines are needed to register the images. It is assumed that the images to be registered contain region boundaries with straight segments that appear in both images. Homologous lines in the images are not required to have the same endpoint.

To speed up the process of finding homologous lines in images, lines in each image are grouped, and information about each group is used to facilitate search for the homologous lines. One method groups lines according to the vanishing points the lines belong to, and another method groups lines using spatial information on the two sides of each line.

This software works best on nadir-view aerial and satellite images. Homologous lines are determined in two steps. First, the images are reduced in size to reduce possible local geometric differences between the images. Then correspondence is established between lines in the images assuming the images are