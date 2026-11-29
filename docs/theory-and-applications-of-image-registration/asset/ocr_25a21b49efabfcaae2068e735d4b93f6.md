# # 11

# # Multitemporal Image Registration

# ## 11.1 Introduction

Aerial images of urban scenes are rich in line features. Lines are geometric features that remain stable under changes in camera view angle. They represent straight segments along the boundary between regions of different properties. Even when the properties of individual regions change over time, as long as properties of adjacent regions remain different, boundaries between the regions and, therefore, the straight segments along the boundaries remain unchanged.

The problem addressed in this chapter is as follows: Given two aerial images of a planar scene taken at different times, it is required to register the images using line features in the images. A planar scene is considered one where local changes in scene elevation are negligible compared to the distance of the camera to the scene center.

The relation between images of a planar scene can be most generally described by a 2-D projective or homography transformation. Due to radiometric differences between the images, some lines in the scene may be detected in only one of the images, and for the lines that are detected in both images, homologous lines may have different endpoints.

An example of the kind of images to be registered is given in Fig. 11.1. Figure 11.1a shows an aerial image of the O'Hare International Airport, and (b) shows another image of the same area taken in a different season. These images are courtesy of Microsoft Bing and Google Maps. Land-cover changes occurring due to change of season are visible; however, there are man-made structures that remain unchanged from one season to another. Lines detected in the images by a least-squares line-fitting method (Section 4.5) are shown. These lines will be used to register the images.

In the following sections, steps in the registration of multitemporal aerial images using lines in images are detailed and experimental results using various multitemporal images are provided. Throughout this chapter, line