![](bbox=[0.136, 0.062, 0.863, 0.218])

FIGURE 21.10: Spatial filters with template (top), original (icon on the left) and result (bottom).

# ## 21.4.1 Preprocessing and Filtering

Basically all images from biomedical imaging modalities and especially those from smartphone-cameras are noisy and contain artifacts. Therefore, preprocessing is required before the data can be used for analysis. Additional preprocessing can also help to prepare the image for certain analysis tasks, such as edge detection. Most of the preprocessing algorithms are low in computation time and memory requirements and hence suitable for mobile devices. Here, three common 2D filters will be discussed (Figure 21.10) [3]:

+   1. Gaussian filter: A Gaussian filter is commonly used to remove noise and recording artifacts from an image by blurring. The filter consists of a multidimensional Gaussian distribution that is convolved with the image. For convolution, the center value is replaced with the accumulated weighted values according to the mask. High frequency noise in the image is thereby reduced (Figure 21.10(a)).

+   2. Median filter: The media filter is also used to reduce noise. For this filter, a sliding window with a fixed size (here a 3x3 pixel) is moved across the image. The center point of the window is replaced by the median value within the window. For median computation, the image pixel values at current mask position (A to I) are sorted, and the center is replaced by the fifth value in the sorted row. This removes outliers in an otherwise smooth area while maintaining the value of the majority of the pixels (Figure 21.10(b)).

+   3. Sobel filter: The Sobel filter is used to enhance edges in the image. For this, an asymmetric filter is convolved with the image (Figure 21.10(c)). The mask that is visualized in Figure 21.10, is sensitive to vertical edges, in particular to vertical edges from black to white. Usually, this mask is turned by 90° and the signs are changed ending up with a set of eight different masks. All eight masks are applied individually and, for instance, the maximum is used as a replacement for the center pixel to obtain an edge map.

# ## 21.4.2 Feature Extraction

Features are simplified descriptors of an image or part of an image. Features are used to compare two images, or find similarities or shared objects between multiple images. Image features can be either global (describing the image as a whole) or local (describing a part of any size of the image). A very basic global image feature is the image histogram (Figure 21.11). A histogram is a probability distribution of the pixel/voxel values in the image. For each possible value, the number of occurrences is counted in the image. This results in a very simplified representation as information on the intensity is maintained, but all spatial information is lost. Global features, such as the shape