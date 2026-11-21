
// in device code:
float4 coord;
coord[0]=1;
coord[1]=1;
float4 coord2 = {0.1, 0.2};
// in host code:
cl_int4 color;
color.r = 255;
color.g = 0;
color.b = 0;

The following function returns four float numbers in the range [0,1] for images created with a channel type of CL_UNORM_INT8 or CL_UNORM_INT16. If the channel type is signed (i.e., CL_SNORM_INT8 or CL_SNORM_INT16) the color components are in the range [-1, 1].

```
float4 read_imagef(
read_only image2d_t image, // Image object of type 3D (IN)
sampler_t sampler, // Sampler reference (IN)
float2 coord); // Array of pixel coordinates (x,y,z).
// The fourth coordinate is ignored
// (IN)
```

A kernel that is trying to read pixels from an image object to which it is passed a reference should have the image declared as read_only. Mirroring this, an image object that is used for output duties should be declared in the kernel parameter list as write_only. These conventions are mandatory as they generate compilation errors if they are not satisfied.

Since OpenCL 2.0, a read_write qualifier is available, which means that an image can be processed in place, without the need to allocate a duplicate-sized memory object.

In order to set the pixel value in a 2D image, one can use:

```
// Suitable for images with normalized signed or unsigned pixel
// values, like , e.g., CL_SNORM_INT8. Floating point colors in
// the range [0,1] or [-1,1] will be converted accordingly
void write_imagef(
write_only image2d_t image, // Image object of type 3D (IN)
int2 coord, // Pixel coordinates (x,y)
// must be in the range
// [0, width-1], y must be in
// the range [0, height-1]
float4 color) // Color components (IN)
// Suitable for images with unnormalized signed pixel values
// like , e.g., CL_SIGNED_INT8
void write_imagef(
write_only image2d_t image,
int2 coord,
int4 color) // <= Signed color components
// Suitable for images with unnormalized unsigned pixel values
// such as CL_UNSIGNED_INT8
void write_imageui(
    write_only image2d_t image,
    int2 coord,
    uint4 color) // <= Unsigned color components
```

It should be clear that the suffix in the write_image* function name specifies what kind of color values are expected and that all coordinates must be integer values within the image boundaries.

The list of read_image* and write_image* functions is quite long and they have preconditions based on the type of image they operate on and the type of pixel values supplied (floating point or integer). Mentioning all the variations is beyond the scope of this book. The interested reader should look up the OpenCL API reference.

In order to put all the above to use, we will examine the application of image convolution, which we first explored in terms of design in Section 2.2. Image convolution is considered to be a low-level image processing operation that manipulates the input image pixels by “multiplying” each pixel and its immediate neighborhood with a fixed-size, square matrix called a kernel (nothing to do with an OpenCL kernel). Based on the selection of kernel cell values, a wide variety of filtering operations can be performed, including blurring, edge detection, sharpening, etc.

If we feed the input and output image objects to an OpenCL kernel, alongside the convolution filter/kernel values, we can have the following implementation:

### Listing 7.8: OpenCL kernel for image convolution. Each work item corresponds to one input image pixel.

```
// File : imageConv.cl
kernel void imageConv (
    read_only image2d_t in, // Input image object
    int w, // Input width in pixels
    int h, // Input height in pixels
    constant float *filter, // Conv. kernel cell values
    int fdm, // Conv. matrix side
    write_only image2d_t out, // Output image object
    sampler_t s) // Sampler for retrieving the <-
{
    input pixels
    int xID = get_global_id (0);
    int yID = get_global_id (1);
    // check if work item is corresponding to an actual pixel
    if (xID < w && yID < h) {
    int filtCenter = fdm / 2;
    int filtIdx = 0;
    float newPixel = 0;
    int2 coord = { xID, yID };
    for (int yOff = -filtCenter; yOff <= filtCenter; yOff++)
{
   coord.y = yID + yOff;
   coord.x = xID - filtCenter;
   for (int xOff = -filtCenter; xOff <= filtCenter; xOff++)
   {
      int4 oldP = (int4) read_imagei (in, s, coord);
      newPixel += oldP.x * filter[filtIdx];
      filtIdx++; // works only if the inner loop is for x-axis iteration
      coord.x++;
   }
}
coord.x = xID;
coord.y = yID;
int4 newP = { (int) newPixel, 0, 0, 0 };
write_imagei (out, coord, newP);
}
```

The coord structure is used above to access pixels in the input and output images. Each work item is dedicated to one image pixel, whose coordinates are identified by lines 11 and 12. The two nested for loops starting at line 20 iterate over the pixels centered around (xID, yID), multiplying each pixel with the corresponding filter weight and accumulating the results (line 27).

Line 26 retrieves four color components (individually accessed as mandated by the read_image* functions, although our image is using only the R channel (see oldP.x on line 27). Similarly, the final new pixel color is saved on line 36, again using four color components, of which just the x field is set.

A noteworthy feature of the imageConv kernel is that the filter parameter is declared as constant, which allows OpenCL to utilize constant specific caches if available on the target device.

A simple blurring operation can be performed by using this 3 x 3 kernel:

\( K = \frac{1}{16} \cdot \begin{bmatrix} 1 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 1 \end{bmatrix} \quad (7.1) \)

Such a matrix is defined on lines 80-83 of the following host code that “drives” the OpenCL kernel:

### Listing 7.9: Host code for invoking the kernel of Listing 7.8.

```
// File : image_conv.cpp
#include "cl_utility.h"
#include <CL/cl2.hpp>
#include "common/png.cpp"
...
static cl_context cont = 0;    // initialize for cleanup check
static cl_command_queue q = 0;
static cl_program pr = 0;
static cl_kernel kernel = 0;
static cl_mem d_inImg = 0, d_outImg = 0, d_filter = 0;
// ========================================================================
void cleanup()
{
    if (d_inImg != 0)
        clReleaseMemObject (d_inImg);
    . . .
}

// ========================================================================
int main (int argc, char **argv)
{
    cl_int errNum;
    cl_device_id devID;
    cl_event filTrans, imgTrans, kernComplete;

    setupDevice (cont, q, NULL, devID);

// //
// read program source and build it
if ((setupProgramAndKernel (devID, cont, "imageConv.cl", pr, 
    imageConv, kernel))
{
    cleanup();
    return 1;
}

// host-side memory allocation & I/O
PGMImage inImg (argv[1]);

float filter[] = { 1.0 / 16, 2.0 / 16, 1.0 / 16,
    2.0 / 16, 4.0 / 16, 2.0 / 16,
    1.0 / 16, 2.0 / 16, 1.0 / 16
};
int filterSize = 3;

// allocate memory on the target device and copy data from the host to it

// image specification
cl_image_desc imgDesc;
imgDesc.image_type = CL_MEM_OBJECT_IMAGE2D;
imgDesc.image_width = inImg.x_dim;
imgDesc.image_height = inImg.y_dim;
imgDesc.image_row_pitch = 0;
imgDesc.num_mip_levels = 0;
imgDesc.num_samples = 0;
imgDesc.mem_object = NULL;

cl_image_format imgfmt;
imgfmt.image_channel_order = CL_R;
imgfmt.image_channel_data_type = CL_UNSIGNED_INT8;

// Input image
d_inImg = clCreateImage (cont, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, &imgfmt, &imgDesc, inImg.pixels, &errNum);
if (isError (errNum, "Failed to create device input image"))
{
    cleanup();
    return 1;
}

// Output image
d_outImg = clCreateImage (cont, CL_MEM_WRITE_ONLY, &imgfmt, &imgDesc, NULL, &errNum);
if (isError (errNum, "Failed to create device output image"))
{
    cleanup();
    return 1;
}

// Device filter
d_filter = clCreateBuffer (cont, CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR, 9 * sizeof (float), &filter[0], &errNum);
if (isError (errNum, "Failed to create device filter buffer"))
{
    cleanup();
    return 1;
}

// Image sampler
cl_sampler_properties prop[] = { CL_SAMPLER_NORMALIZED_COORDS, CL_FALSE, 0 };
cl_sampler sampler = clCreateSamplerWithProperties (cont, prop, &errNum);
if (isError (errNum, "Failed to create sampler"))
{
    cleanup();
    return 1;
}

//---------------------------
// specify the parameters that will be used for the kernel execution
// set up the work item index space and group size
```
