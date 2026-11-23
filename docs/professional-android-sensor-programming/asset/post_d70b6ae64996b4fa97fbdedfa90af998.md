
i + LOCAL_THRESH);
int nStart = Math.max(0, i - LOCAL_THRESH);
// the code for computing BCompressed goes here ...
nPixVal = 0;
nPixCount = 0;
}

The scan for the barcode start is very simple — you simply look for the pattern "00101" in the bCompressed array (the black-white-black bar pattern at the beginning of the barcode will always be preceded by some white space). On finding it, you look for the corresponding pattern ("10100") at the position corresponding to the barcode end. If you find both patterns, you attempt to decode the barcode.

Using all this code you can scan a barcode like the one in Figure 12-4.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_313_0.png)

**TRY THIS**
Select the Barcode button and point the camera at the barcode in Figure 12-4.

Although this method shows some basic image processing concepts, is very fast, and works for well-behaved barcode images, it is far from perfect. The barcode is assumed to be positioned so that its white and dark elementary bars are all exactly the same integral width, and start, approximately, at an integral position in the image. Neither of these assumptions may be true — especially the assumption that the elementary bars are all the same width. When the paper the barcode pattern is printed on is not perpendicular to the line of sight from the camera, the elementary bars at one end of the barcode will be wider than the other. This is especially true because you expect the camera to be quite close to the barcode when scanning. In other words, you need to take into account perspective distortion of the barcode.

The best place to go for further understanding of how to process barcodes is the Zxing Google code site (http://code.google.com/p/zxing/). The code there not only handles perspective distortion and other image processing issues correctly and efficiently, but it also handles a very wide variety of barcodes, including both one-dimensional and two-dimensional codes. And it has implementations of barcode scanning for Android, J2ME, and many other platforms. This code has become the open source standard for barcode scanning — you've probably already used it on your Android device.

## SUMMARY

In this chapter you learned how to build an `Activity` that controls the camera, including camera selection, zoom, focus, and other hardware camera parameters. The `Activity` used the camera preview to show the camera image, and you saw how to control the camera’s autofocus and how to capture the preview image and use it in a simple barcode recognition program. You also learned about the structure of the NV21 format, which is Android’s default preview image format, and the design of EAN-13 barcodes.

The next chapter delves further into image processing, describing how image processing programs are structured, and introduces JJIL, a library designed for image processing on mobile devices. You’ll learn how to use JJIL to build image processing programs. The chapter concludes with an Android logo recognition program, which shows how to start with the color preview image, turn it into a form useful for processing, detect pixels of a certain color, extract regions of those pixels, pick out the most likely Android logo by size and color, and display its position — all quickly enough to track the logo as the user moves the device.

## Image-Processing Techniques

### WHAT'S IN THIS CHAPTER?

- Explaining how image-processing programs work
- Using JJIL to do image processing
- Example image-processing pipelines

In Chapter 12 you learned how to access and control Android's camera and to capture and process images. But there is much more to image processing than merely knowing how to capture images. Techniques have been developed over decades for dealing with a wide variety of problems in image processing, and these techniques can be applied directly to image processing in Android, with some care. This chapter shows you how to employ these techniques, first by describing the structure of image-processing programs in general, and then by illustrating image-processing program development with example programs.

### THE STRUCTURE OF IMAGE-PROCESSING PROGRAMS

Image-processing programs have a characteristic structure that is driven by the need to transform large input images into a much smaller collection of meaningful results. The designers of image-processing programs take advantage of this characteristic structure in two ways: first, by designing data and control structures that match this characteristic structure, and second, by developing algorithms that can be used again and again in different image-processing programs.

### The Image-Processing Pipeline

Image-processing programs are generally structured as an image-processing pipeline: that is, they operate as a series of steps on images, starting with the input image, and at each stage transforming the image into a more useful — and often, smaller — image, or possibly into a different data structure. For example, in an Android image-processing program you may start with an input image in the NV21 color image format, transform that image into an RGB image, make some measurement (for example, of white balance) on that image, apply that measurement to the RGB image to produce a new RGB image (for example, using the white-balance measurement to do color correction), and then do further processing to extract some object of interest.

With the image-processing pipeline it is possible to consider each step as a separate unit, to make sure it is doing the right thing, and to swap in other steps to improve performance. In the color correction example just mentioned, one white-balance measurement can be substituted for another with little to no impact on the other stages except for, possibly, improved performance.

### Common Image-Processing Operations

Broadly speaking, two different types of image-processing operations exist: those that take an image as input and produce a new image, and those that take an image and produce a different type of data structure. This section looks at the different kinds of each of these operations, taking them roughly in the order from the simplest computations to the most complex. You will often see them applied in this order in image pipelines because you want to apply the simplest operations early, when the image is large, reserving the more complex operations for later, when the amount of data has been reduced.

### Image-to-Image Operations

Point operations apply a mathematical operation to the individual image pixels. Examples are:

- Thresholding: a simple threshold operation assigns 0 to values less than a certain value, called the threshold, and 1 to values greater than the threshold. You used thresholding in Chapter 12 to change the input image values (which ranged in value from 0 to 255) to binary values for recognizing the barcode. Figure 13-1 shows a thresholding operation.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_317_0.png)

FIGURE 13-1: Thresholding an image

Histogram equalization: Histogram equalization is a way of improving image contrast. A histogram is a frequency count of pixel values. Images with poor contrast tend to have histograms that are “bunched up” in a small portion of the potential image values. An example is shown in Figure 13-2. In the original image the strawberry has low contrast, with pixel values only in the midrange, as the histogram shows. Histogram equalization reassigns pixel values so the histogram is stretched out over the full range of pixel values. The resulting image has much higher contrast, and it is easier to pick out features that may be of interest, such as the seeds.

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_318_0.png)

FIGURE 13-2: Histogram equalization

Conversion: Conversion operations are point operations of a special kind: you take an image of one type and convert it to another type without interpreting the contents of the image pixels in any other way. For example, you might convert an Android NV21 color image into an RGB color image, or convert an RGB color image into a gray image. Conversion operations are usually quite fast and can be implemented with table lookup or heavily optimized calculation. For example, the calculation used to convert the NV21 image, which represents colors with YUV (input integer values nY, nU, and nV), to the RGB color space (output integer values nR, nG, and nB), used in calculation, is:

```
int ny = nY - 16;
int nu = nU - 128;
int nv = nV - 128;
int nR = Math.max(0, Math.min(255, (( 298 * ny + 409 * nv + 128) >> 8)));
int nG = Math.max(0, Math.min(255, (( 298 * ny - 100 * nu - 208 * nv + 128) >> 8)));
int nB = Math.max(0, Math.min(255, (( 298 * ny + 516 * nu + 128) >> 8)));
```

You learn more about the NV21 image later in this chapter.

Reduction: In reduction operations, you reduce the size of the image by a constant factor, for example by averaging 2 × 2 square pixel areas to halve the image width and height. These operations are frequently optimized with mathematical tricks like the one used to compute the local threshold in barcode detection in Chapter 12. The cumulative sum of pixels was calculated so you could calculate the sum of pixels from 1+i to j just by subtracting cumulativeSum[i] from cumulativeSum[j].

Spatial transformation: Spatial transformation operations rearrange the positions of the pixels without changing their values, for example by rotating or stretching them. You can implement these operations efficiently using table lookups.
