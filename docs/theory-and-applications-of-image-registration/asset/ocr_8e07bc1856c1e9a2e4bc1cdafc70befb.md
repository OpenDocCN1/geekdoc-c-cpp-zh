![](bbox=[0.1, 0.07, 0.9, 0.16])

Figure A.58 (a), (b) Menus associated with the 3-D view.

To synchronize the three orthogonal views, choose **Synchronize views** from the menu associated with one of the orthogonal views (Fig. A.57). This method of display ensures that the point of interest within the volume appears in all views, making it possible to see the point’s surroundings. While in this viewing mode, the **Synchronize views** entry will change to **Normal view**. To return to the original viewing mode, choose **Normal view** from the menu. The normal viewing mode makes it possible to go through the slices in the three orthogonal directions independently.

To register the images, first choose the tools to be used in the registration. To select the desired transformation model, choose **Let transformation model be** from the menu and then one of the options from the submenu (Fig. A.59a). **Rigid** is the default transformation. If the images should be registered nonrigidly, choose either **Local weighted linear** or **Volume spline**. Local weighted linear is a blending of local rigid transformations and is an approximation method. Volume spline is a global interpolation method.

Two feature point detection methods are provided. One method finds centers of 3-D dark and bright blobs and another method finds 3-D corners. To select a feature point detection method, choose **Let points represent** from the menu (Fig. A.57) and then either **3-D blob centers** or **3-D corners** from the submenu (Fig. A.59b). The default method is **3-D corners**.

To select the number of homologous points to be used to determine the transformation parameters, choose **Set maximum no. of homologous points to** from the menu (Fig. A.57) and then one of the numbers in the submenu (Fig. A.59c). The default number is 100. The larger the number of homologous points, the longer it takes to find them.

![](bbox=[0.05, 0.7, 0.95, 0.8])

Figure A.59 Various options for (a) image transformation, (b) feature point detection, (c) number of homologous points, and (d) the similarity measure used by template matching to find homologous points in the images.