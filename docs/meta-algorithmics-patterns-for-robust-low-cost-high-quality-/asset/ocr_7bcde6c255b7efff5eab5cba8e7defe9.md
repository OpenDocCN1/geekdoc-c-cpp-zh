accuracy, even when significant image compression or down-sampling is employed. In this section, we investigate another important approach for streamlining image understanding tasks for later parallel processing. This approach, termed componentization through decomposition, employs the use of separating an image into different relative or absolute image planes for separate, usually parallel processing.

There are a number of means of performing componentization through decomposition. An obvious one is JPEG compression, which decomposes image blocks into their discrete cosine transform (DCT) coefficients. Certain types of image analysis (e.g., shape matching and signal processing) can be performed directly on the DCT coefficients. Other examples include decomposing the image into distinct channels of information, including, for example, the following:

+   1. Red, green, and blue (RGB) channels
+   2. Cyan, magenta, and yellow (CMY) channels
+   3. Hue, saturation, and lightness (HSL) channels
+   4. Luma, blue-difference chroma, and red-difference chroma (YCbCr) channels

After decomposing an image into its channels, each channel can be processed separately (i.e., in parallel) and generally much more rapidly, since each is only one-third the size of the original image. One such image decomposition is shown in Figure 5.9: 5.9a is the original image, 5.9b is the hue image, 5.9c is the saturation image, and 5.9d is the intensity, or luminance, image.

Image decomposition instantly prepares a single image—even an image already prepared for parallelization by component—for improved parallel processing by trifurcating an image, with an expected disproportionate (i.e., greater than a factor of three) improvement in image processing throughput. Such an approach can also be used to improve overall image understanding accuracy. For example, consider separation of foreground from background. The three maps—for example, hue, saturation, and luminance—can each be binarized (thresholded) upfront to define the background and foreground parts of an image. Only where all three maps are above their appropriate threshold values do we define the overall image background. This prevents the determination of false positives for the background.

# 5.2.2.4 Image Understanding Recapitulation

Image understanding is a very broad field, and this section has only scratched the surface on a limited set of image analysis approaches—primarily image segmentation. I have omitted entirely such complex image understanding technologies as face detection and recognition, object tracking, scene recognition, and medical imaging. Nevertheless, focusing on simple image segmentation allowed a more limpid illustration of how to employ model down-sampling and componentization through decomposition, the two new parallelism-by-component-enabling approaches introduced in this section.

The discussion on model down-sampling (Section 5.2.2.2) was initially focused on image down-sampling, since it is clear that reducing the size of an image has disproportionate improvement on processing throughput. The results of Table 5.11 show, perhaps surprisingly, that this simplest of model down-sampling approaches can result in increased accuracy even as it aims for improved throughput. As a second form of model down-sampling, the data in