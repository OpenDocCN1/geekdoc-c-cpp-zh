![](bbox=[0.09, 0.12, 0.41, 0.39])

FIGURE 13.29 Button group with radio buttons

![](bbox=[0.54, 0.12, 0.88, 0.39])

FIGURE 13.30 Button group: choice of color for string

Figure 13.29 shows the initial configuration of the GUI: the button group is in place, as are the buttons (but neither is chosen).

Once a radio button has been chosen, the ‘SelectionChosenFcn’ chooses the color for the string, which is printed in a static text box on the right, as shown in Figure 13.30.

# ## Explore Other Interesting Features

+   - Several **audio file formats** are used in industry on different computer platforms. Audio files with the extension “.au” were developed by Sun Microsystems; typically, they are used with Java and Unix, whereas Windows PCs typically use “.wav” files that were developed by Microsoft. Investigate the MATLAB functions **audioread**, **audiinfo**, and **audiowrite**.
+   - Investigate the **colorcube** function, which returns a colormap with regularly spaced R, G, and B colors.
+   - Investigate the **imfinfo** function, which will return information about an image file in a structure variable.
+   - Investigate how colormaps work with image matrices of types **uint8** and **uint16**.
+   - In addition to true color images and indexed images into a colormap, a third type of image is an intensity image, which is used frequently for grayscale images. Investigate how to use the image scale function **imagesc**.
+   - The **uibuttongroup** function is used specifically to group together buttons; other objects can be grouped together similarly using the **uipanel** function. Investigate how this works.