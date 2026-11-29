![](bbox=[0.105, 0.115, 0.845, 0.405])

Figure 6.16 (a and b) Two off-nadir-view images of a local airport with the dominant orientation in each image obtained from the orientation of the image's dominant vanishing point. The dominant orientation of each image is shown by a yellow line passing through the image center. (c) Reorientation of image (b) so its dominant orientation aligns with that of image (a). (d) Overlaying images (a) and (c).

the result. Bringing images of a scene taken from different views into the same orientation simplifies many image analysis tasks, including template matching, which plays a critical role in image registration.

If a nadir-view image of a scene produces a dominant vanishing point that is at infinity, when two images of the same scene are obtained at opposing angles, the obtained vanishing points will be at opposing sides of the origin. Therefore, the rotational difference between two images obtained from the dominant vanishing points of the images could be off by \(\pi\).

# 6.9 Further Reading

Although usefulness of lines in image registration has been demonstrated [20–25], very little work on automatic registration of images using lines exists in the literature. The main difficulty has been in determining the correspondence between lines in the images.

Krüger [26] selected two random lines from each image, considered them corresponding to each other, and used their endpoints as homologous points to determine the parameters of a homography to register the images. After transforming lines in the test image with the obtained homography, if the degree of