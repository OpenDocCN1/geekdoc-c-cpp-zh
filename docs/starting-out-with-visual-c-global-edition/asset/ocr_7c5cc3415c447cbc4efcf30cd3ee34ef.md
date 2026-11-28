# Figure 8-19 The Images Collection Editor window

![](bbox=[0.283, 0.113, 0.853, 0.433])

Figure 8-20 shows the Images Collection Editor window after four images have been added. The names of the images, which are shown in the Members list, are 2_Clubs.bmp, 2_Diamonds.bmp, 2_Hearts.bmp, and 2_Spades.bmp. Notice that an index value appears next to each image's name. You will use the index value later to retrieve images from the control. When you have added all the images that you want, click the OK button.

# Figure 8-20 Four images added

![](bbox=[0.393, 0.573, 0.873, 0.833])

If you know the index value for a particular image, you can retrieve that image from the ImageList control and display it in a PictureBox. The following code shows an example. Assume myImageList is the name of an ImageList control and myPictureBox is the name of a PictureBox control.

```
myPictureBox.Image = myImageList.Images[5];
```