is obtainable with lossy JPEG images, which are visibly almost indistinguishable from the original. This closeness accounts for the popularity of the JPEG format for sending images over the Internet. Most digital cameras produce images in JPEG and RAW formats. The RAW format gives the uncompressed RGB data plus a large amount of header information, including the date, the resolution, and the distribution of the colors.

The large number of image formats poses problems for the graphics API. Although some image formats are simple, others are quite complex. The OpenGL API avoids the problem by supporting only blocks of pixels, as compared to images formatted for files. Most of these OpenGL formats correspond to internal formats that differ in the number of bits for each color component and the order of the components in memory. There is limited support for compressed texture images but not for the standard formats such as JPEG. Hence, although OpenGL can work with images that are arrays of standard data types in memory, it is the application programmer’s responsibility to read any formatted images into processor memory and write them out as formatted files. We will not deal with these issues here, as any discussion would require us to discuss the details of particular image formats. The necessary information can be found in the Suggested Readings at the end of the chapter.

We can also obtain digital images directly from our graphics system by forming images of three-dimensional scenes using the geometric pipeline and then reading these images back. We will see how to do the required operations later in the chapter.

# ## 7.3 WRITING INTO BUFFERS

In a modern graphics system, a user program can both write into and read from the buffers. There are two factors that make these operations different from the usual reading and writing into computer memory. First, we only occasionally want to read or write a single pixel or bit. Rather, we tend to read and write rectangular blocks of pixels (or bits), known as **bit blocks**. For example, we rasterize an entire scan line at a time when we fill a polygon; we write a small block of pixels when we display a raster character; we change the values of all pixels in a buffer when we do a clear operation. Hence, it is important to have both the hardware and software support a set of operations that work on rectangular blocks of pixels, known as **bit-block transfer (bitblt)** operations, as efficiently as possible. These operations are also known as **raster operations (raster-ops)**.

Suppose that we want to take an n × m block of pixels from one of our buffers, the source buffer, and to copy it into either the same buffer or another buffer, the destination buffer. This transfer is shown in Figure 7.4. A typical form for a bitblt write operation is

```
write_block(source, n, m, x, y, destination, u, v);
```

where source and destination are the buffers. The operation writes an n × m source block whose lower-left corner is at (x,y) to the destination buffer starting at