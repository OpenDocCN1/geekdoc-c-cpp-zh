# ## 2.1 Histogram Stretching methods

Histogram stretching methods expand the original histogram distribution to domain-wide grayscale as shown in Figure 1, the re-distribution can provide a better contrast effect since the adjacent gray level have been lengthen to strengthen the difference between the pixel with adjacent gray level. The method is the most prevalent method to be utilized such as Histogram Stretching method (HS) [2], Improved Histogram Stretching method (IHS) [3], localized contrast manipulation method [4], and Automatic Video Contrast Enhancement [5].HSand IHS are applied to stretch the histogram of image to full dynamic range and suitable to use on centralized histogram ofimage.

![](bbox=[0.18, 0.27, 0.48, 0.42])

![](bbox=[0.52, 0.27, 0.82, 0.42])

Fig. 1. Histogram stretching

For the localized contrast manipulation method, it achieves the enhancement by obtaining local statistical information, and then obtaining the function to transfer the effect of images. The method of Automatic Video Contrast Enhancement performs histogram analysis by computing some statistic information of the image to select the mapping function for enhancing.

This type of methods are relatively simple than other methods. The disadvantage of these methods is that they cannot provide precise image contrast enhancement effect because it is noise influence and variability less transfer functions.

# ## 2.2 Histogram Equalization Methods

For histogram equalization based methods, the original idea named Histogram Equalization, abbreviated as HE [6] method, is very popular for enhancing the contrast of an image. As shown in Figure 2, the method performs the remapping in the gray levels to produce uniform distribution in the order of input images. But it is also being criticized that it always causes unacceptable visual artifacts.There are many solutions had been proposed to conquer the weakness of the traditional HE method.Although the transfer function can derive enhanced images by contrast enhancement, HE cannot control the effect of enhancement. Moreover, while histogram is centralized in a narrow area, the method tends to produce undesirable artifacts.