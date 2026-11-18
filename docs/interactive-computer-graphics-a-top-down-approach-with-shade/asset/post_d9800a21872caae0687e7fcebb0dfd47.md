
![](img/35e619ad054ed9864569136343c33f02_389_0.png)

limited resolution, both spatially and in depth. We can define a (two-dimensional)¹ buffer as a block of memory with n × m k-bit elements (Figure 7.1).

We have used the term frame buffer to mean the set of buffers that the graphics system uses for rendering, including the front and back color buffers, the depth buffer, and other buffers the hardware may provide. These buffers generally reside on the graphics card. Later in this chapter, we will extend the notion of a frame buffer to include other buffers that a system might provide for off-screen rendering operations. For now, we will work with just the standard color buffer.

At a given spatial location in the frame buffer, the k bits can include 32-bit RGB colors, integers representing depths, or bits that can be used for masks. Groups of bits can store 1-byte representations of color components, integers for depths, or floating-point numbers for colors or depths. Figure 7.2 shows the OpenGL frame buffer and some of its constituent parts. If we consider the entire frame buffer, the values of n and m match the spatial resolution of the display. The depth of the frame buffer—the value of k—can exceed a few hundred bits. Even for the simple cases that we have seen so far, we have 64 bits for the front or back color buffers and 32 bits for the depth buffer. The numerical accuracy or precision of a given buffer is determined by its depth. Thus, if a frame buffer has 32 bits each for its front and back color buffers, each RGBA color component is stored with a precision of 8 bits.

When we work with the frame buffer, we usually work with one constituent buffer at a time. Thus, we shall use the term buffer in what follows to mean a particular buffer within the frame buffer. Each of these buffers is n × m and is k bits deep. However, k can be different for each buffer. For a color buffer, its k is determined by how many colors the system can display, usually 24 for RGB displays and 32 for RGBA displays. For the depth buffer, its k is determined by the depth precision that the system can support, often 32 bits to match the size of a floating-point number or an integer. We use the term bitplane to refer to any of the k n × m planes in a buffer, and pixel to refer to all k of the bits at a particular spatial location. With this definition, a pixel can be a byte, an integer, or even a floating-point number, depending on which buffer is used and how data are stored in the buffer.

The applications programmer generally will not know how information is stored in the frame buffer, because the frame buffer is inside the implementation which the programmer sees as a black box. Thus, the application program sends (writes or draws) information into the frame buffer or obtains (reads) information from the frame buffer through OpenGL functions. When the application program reads or writes pixels, not only are data transferred between ordinary processor memory and graphics memory on the graphics card, but usually these data must be reformatted to be compatible with the frame buffer. Consequently, what are ordinarily thought of as digital images, for example JPEG, PNG, or TIFF images, exist only on the application side of the process. Not only must the application programmer worry how to decode particular images so they can be sent to the frame buffer through OpenGL functions, but the programmer also must be aware of the time that is spent in the movement of digital data between processor memory and the frame buffer. If the application programmer also knows the internal format of how data are stored in any of the buffers, she can often write application programs that execute more efficiently.

![](img/35e619ad054ed9864569136343c33f02_390_0.png)

FIGURE 7.2 OpenGL frame buffer.

## 7.2 DIGITAL IMAGES

Before we look at how the graphics system can work with digital images through pixel and bit operations, let's first examine what we mean by a digital image. Within our programs, we generally work with images that are arrays of pixels. These images can be of a variety of sizes and data types, depending on the type of image with which we are working. For example, if we are working with RGB images, we usually represent each of the color components with 1 byte whose values range from 0 to 255. Thus, we might declare a 512 × 512 image in our application program as

```
GLubyte myimage[512][512][3];
```

or, if we are using a floating-point representation,

```
typedef vec3 color3;
color3 myimage[512][512];
```

If we are working with monochromatic or luminance images, each pixel represents a gray level from black (0) to white (255), so we would use

```
GLubyte myimage[512][512];
```

One way to form digital images is through code in the application program. For example, suppose that we want to create a 512 x 512 image that consists of an 8 x 8 checkerboard of alternating red and black squares, such as we might use for a game. The following code will work:

```
color3 check[512][512];
color3 red = color3(1.0, 0.0, 0.0);
color3 black = color3(0.0, 0.0, 0.0);

for ( int i = 0; i < 512; i++)
  for( int j = 0; j < 512; j++)
    {
    check[i][j] = (((i+j)/64) % 64 ? red : black);
    }
```

Usually, writing code to form images is limited to those that contain regular patterns. More often, we obtain images directly from data. For example, if we have an array of real numbers that we have obtained from an experiment or a simulation, we can scale them to go over the range 0 to 255 and then convert these data to form an unsigned-byte luminance image or over 0.0 to 1.0 for a floating-point image.

There is a third method of obtaining images that has become much more prevalent because of the influence of the Internet. Images are produced by scanning continuous images, such as photographs, or produced directly using digital cameras. Each image is in one of many possible “standard” formats. Some of the most popular formats are GIF, TIFF, PNG, PDF, and JPEG. These formats include direct coding of the values in some order, compressed but lossless coding, and compressed lossy coding. Each format arose from the particular needs of a group of applications. For example, PostScript (PS) images are defined by the PostScript language used to control printers. These images are an exact encoding of the image data—either RGB or luminance—into the 7-bit ASCII character set. Consequently, PostScript images can be understood by a large class of printers and other devices but tend to be very large. Encapsulated PostScript (EPS) are similar but include additional information that is useful for previewing images. GIF images are color index images and thus store a color table and an array of indices for the image.

TIFF images can have two forms. In one form, all the image data are coded directly. A header describes how the data are arranged. In the second form, the data are compressed. Compression is possible because most images contain much redundant data. For example, large areas of most images show very little variation in color or intensity. This redundancy can be removed by algorithms that result in a compressed version of the original image that requires less storage. Compressed TIFF images are formed by the Lempel-Ziv algorithm that provides optimal lossless compression allowing the original image to be compressed and recovered exactly. JPEG images are compressed by an algorithm that allows small errors in the compression and reconstruction of the image. Consequently, JPEG images have very high compression ratios, that is, the ratio of the number of bits in the original file to the number of bits in the compressed data file, with little or no visible distortion. Figure 7.3 shows

1. We can also have one-, three-, and four-dimensional buffers.

2. Most references often use the term image instead of digital image. This terminology can be confused with using the term image to refer to the result of combining geometric objects and a camera, through the projection process, to obtain what we have called an image. In this chapter, the context should be clear so that there should not be any confusion.
