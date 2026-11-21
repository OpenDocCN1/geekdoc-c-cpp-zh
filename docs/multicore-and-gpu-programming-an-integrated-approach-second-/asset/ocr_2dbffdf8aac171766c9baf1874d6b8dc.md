# ## 7.5.3 Image objects

OpenCL provides special facilities for working with images, simplifying pixel sub-sampling and image boundary access. OpenCL images are opaque objects in the sense that one can access the data only via the built-in functions. The upside to this encapsulation is that OpenCL can utilize the hardware facilities provided by devices to speed up access to image data.

Since version 2.0, OpenCL supports 1D, 2D, and 3D “images,” which are represented by the following symbolic constants:

+   - CL_MEM_OBJECT_IMAGE1D: one-dimensional data,
+   - CL_MEM_OBJECT_IMAGE1D_ARRAY: a linear sequence of 1D “images,”
+   - CL_MEM_OBJECT_IMAGE1D_BUFFER: one-dimensional data, but without the capability of using a sampler,
+   - CL_MEM_OBJECT_IMAGE2D: data stored as a linear sequence of adjacent scan lines,
+   - CL_MEM_OBJECT_IMAGE2D_ARRAY: a sequence of 2D images,
+   - CL_MEM_OBJECT_IMAGE3D: a sequence of 2D images.

In order to allocate and possibly initialize an image object, the following function can be utilized:

```
// Returns a reference to a memory object containing an image
cl_mem clCreateImage(
    cl_context context, // Reference to a valid context (IN)
    cl_mem_flags flags, // Bitfield specifying the access mode (read/write) (IN)
    const cl_image_format *image_format, // Pointer to a structure describing the image format (see below) (IN)
    const cl_image_desc *image_desc, // Pointer to structure describing the image dimensions (IN)
    void *host_ptr, // Pointer to host data that can be used to initialize the image (IN)
    cl_int *errcode_ret) // Additional code for the returned error code (IN/OUT)
```

In terms of representation, an image object is still referenced by a cl_mem instance on the host side.

The first two parameters are identical to the ones used in clCreateBuffer.

The data provided by the host for the initialization of the image object should be a linear sequence of scan lines in the case of a 2D image and a linear sequence of 2D images in the case of a 2D array or 3D image types.

How each pixel of a scan line is structured depends on the cl_image_format parameter, which is a structure defined as having two fields:

```
typedef struct cl_image_format {
    cl_channel_order image_channel_order; // Specifies which color components are available for each pixel
    cl_channel_type image_channel_data_type; // Specifies the size of
```