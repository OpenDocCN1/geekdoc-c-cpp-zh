![](bbox=[0.133, 0.117, 0.483, 0.306])

![](bbox=[0.533, 0.117, 0.85, 0.306])

![](bbox=[0.133, 0.333, 0.483, 0.522])

![](bbox=[0.533, 0.333, 0.85, 0.522])

Figure 11.8 (a), (b) Images of a segment of the New Jersey shoreline before and after Hurricane Sandy. These images are courtesy of NOAA. The described method has found 47 homologous lines in the images, producing the registration and fusion results shown in (c) and (d), respectively.

Overall, 156 lines are detected in Fig. 11.8a, and 108 lines are detected in (b). Via the described line matching algorithm, correspondence is established between 47 of the lines. Homologous lines are shown with the same color in these images. Image (c) shows registration of the before and after images. The registration RMSE in this example is 1.44 pixels. Fusion of the images using the obtained homography is shown in Fig. 11.8d. Red and light blue regions in the fused image represent areas in the scene where changes have occurred due to the hurricane.

Figure 11.9a and b shows GeoEye satellite images of lake Onuma in Sendai, Japan, taken before and after the tsunami of 2011. These images are courtesy of Google. In addition to considerable radiometric differences between the images, there are geometric differences caused by the force of the tsunami. In spite of these differences, there are linear structures, such as roads and bridges, that have been preserved. Overall, 399 lines are detected in the before image