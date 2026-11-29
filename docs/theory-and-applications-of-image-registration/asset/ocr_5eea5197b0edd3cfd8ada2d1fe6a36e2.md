# # 12

# # Open Problems and Research Topics

In the preceding chapters, fundamentals of feature-based image registration were described and a number of applications of image registration were discussed. In this final chapter, open problems in image registration are identified and some of the problems are suggested as topics of research for students and researchers interested in gaining further expertise in image registration.

To register two images, a number of steps must be completed. If any of the steps fails, the entire process fails. A robust image registration system should have redundant and alternate methods so that if one method fails another method can take its place and complete the process. It is possible to find an image pair where none of the methods reported in the literature can satisfactorily register them. Following are some of the causes of image registration failures for which there are no satisfactory solutions.

# ## 12.1 Finding Rotational Difference between Multimodality Images

Since images in different modalities have different structures, homologous features are rarely detected in the images. For this reason, template matching becomes the method of choice in finding homologous points in multimodality images. For template matching to work, however, images must have the same scale and orientation. Scale difference between images is not a problem if pixel dimensions are known. By resampling the test image to the scale of the reference image, both images can be made the same scale; however, rotational difference between the images remains a problem, which should be solved before finding homologous points in the images by template matching.

In Chapter 2, a method for determining the rotational difference between images in the same modality was described. The method may work for some multimodality images, but it may fail for others. There is a need to develop a robust method that can determine the rotational difference between images of a scene captured by different sensors.