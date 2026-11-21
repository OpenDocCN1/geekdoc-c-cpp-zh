
```
} cl_image_format; // each color channel
```

Symbolic constants that could be used for the channel order include CL_RGB, CL_RGBA, CL_ARGB, CL_LUMINANCE – for grayscale images – and others (cl_channel_order is actually an enumerated type). The first example mentioned describes pixels made up of three channels. CL_RGBA and CL_ARGB convey the presence of four color components (three plus alpha). Table 7.3 lists a sample of these constants and what they convey about the pixel formats.

The channel data type is also an enumerated type that specifies the resolution or possible range of values for each of the channels. Samples of the possible values that can be used for this field are listed in Table 7.4. The CL_UNORM_SHORT_555 type is one of several alternatives that exhibit composite pixel representations, where each channel occupies a set of bits (5 in this case) in an unsigned 16- or 32-bit integer.

The final component making up the description of an image is the cl_image_desc structure, which establishes the dimensions and memory allocated per scan line

Table 7.3 A sample of image channel order symbolic constants. A value of 0 or 1 means that the corresponding component is not present and it is assumed to be 0 or 1, respectively. A value of 1 for the alpha channel corresponds to 100% opacity. In CL_LUMINANCE the luminance value is replicated in the red, green, and blue components.

| Symbolic name | Format (R,G,B,A) |
| :--- | :--- |
| CL_R | (X,0,0,0) |
| CL_A | (0,0,0,X) |
| CL_LUMINANCE | (X,X,X,1) |
| CL_RG | (X,X,0,1) |
| CL_RGBA | (X,Y,Z,W) |

Table 7.4 A sample of image channel data types.

| Symbolic name | Description |
| :--- | :--- |
| CL_SNORM_INT8 | Normalized signed 8-bit integer |
| CL_UNORM_INT8 | Normalized unsigned 8-bit integer |
| CL_UNORM_SHORT_555 | Normalized x 5-5-5 4-channel XRGB |
| CL_SIGNED_INT8 | Signed 8-bit integer |
| CL_SIGNED_INT16 | Signed 16-bit integer |
| CL_UNSIGNED_INT8 | Unsigned 8-bit integer |
| CL_UNSIGNED_INT16 | Unsigned 16-bit integer |
| CL_UNSIGNED_INT32 | Unsigned 32-bit integer |
| CL_HALF_FLOAT | 16-bit float |
| CL_FLOAT | Single-precision float |

and/or image in the case of a 2D array or 3D image. The field names make them pretty much self-explanatory:

```
struct cl_mem_image_desc {
    cl_mem_object_type image_type; // ID, 2D etc.
    size_t image_width; // Width in pixels
    size_t image_height; // Height in pixels
    size_t image_depth; // Depth in pixels. Only used for 3D images
    size_t image_array_size; // Number of images in an image array.
    size_t image_row_pitch; // Size of a scan line in bytes. Must be 0 if host_ptr is not NULL. If it is 0, it is calculated as image_width * sizeof(pixel)
    size_t image_slice_pitch; // Size of an image in bytes. Applies only to 1D, 2D arrays and 3D images. If set to 0, it is calculated as image_row_pitch * image_height
    cl_uint num_mip_levels; // Should be set to 0
    cl_uint num_samples; // Should be set to 0
    cl_mem mem_object; // Either NULL or a reference to a valid buffer or image object. Allows the creation of multiple image objects that share the same data
};
```

Getting images in and out of a device requires data transfer similar to the setup used for buffer objects. For example, copying an image object to device memory is the purpose of function:

```
// Transfers image data from the host to a device image object
// Returns an error code or CL_SUCCESS
cl_int clEnqueueWriteImage (
    cl_command_queue queue, // Queue associated with operation (IN)
    cl_mem image, // Reference to device memory obj. (IN)
    cl_bool blocking_write, // Either CL_TRUE or CL_FALSE. If set to CL_TRUE the function will return only when the copy is complete (IN)
    const size_t *origin, // Points to an array of three offsets (x,y,z) that define the starting position of the copy. If y and/or z are not needed because of the image type, they should be set to 0 (IN).
    const size_t *region, // Points to a three-element array that define the width, height and depth of the region to copy. If width and/or depth are not needed because of the image type, they should be set to 1 (IN).
    size_t row_pitch, // Length of each row in bytes. Can be set to 0, which results in its automatic calculation.
    size_t slice_pitch, // Size in bytes of a 2D slice in a 3D image or 2D image array. Can be set to 0 for auto calc. (IN).
    const void *ptr, // Host address to copy from (IN).
    cl_uint num_events, // Number of events in following array (IN)
    const cl_event *evlist, // Pointer to array of events that need to be complete before the operation can start (IN)
    cl_event *event // Pointer to event object that can be used to query the status of the transfer. Can be set to NULL. (IN)
);
```

On the device side, an image object is represented by one of image1d_t, image2d_t, or image3d_t, depending on the type of image used.

Transferring an image from a device to the host requires the use of the clEnqueueReadImage function, which has an identical signature with clEnqueueWriteImage. Of course in the case of clEnqueueReadImage image is the source and ptr is the destination.

Finally, once an image is moved to a device, accessing the individual pixels requires the use of a sampler object. A sampler is responsible for handling access beyond the boundaries, fractional or normalized pixel coordinates (i.e., in the range [0,1]), as well as performing interpolation when required. A sampler can be created with:

```
// Returns a sampler object created to specifications
cl_sampler clCreateSamplerWithProperties(
    cl_context context, // Context to associate with object (IN)
    const cl_sampler_properties *prop, // Null-terminated array of desired properties and their values (IN)
    cl_int *errcode_ret // If not NULL, will be used as a placeholder for the error code if any (IN/OUT)
);
```

The properties list is something we have seen before, e.g., in the creation of a context and a command queue. It is an array containing symbolic names of properties, followed by their assigned value. In the case of a sampler, the available properties are shown by Table 7.5.

A sampler can be also created as a constant in the kernel source, outside the actual kernels, so we do not have to pass it as a kernel parameter with all the additional statement overhead. For example:

Table 7.5 Properties for the creation of a sampler object.

| Symbolic name | Alternative values |
| :--- | :--- |
| CL_SAMPLER_NORMALIZED_COORDS | CL_TRUE (default) CL_FALSE |
| CL_SAMPLER_ADDRESSING_MODE | CL_ADDRESS_MIRRORED_REPEAT CL_ADDRESS_REPEAT CL_ADDRESS_CLAMP_TO_EDGE CL_ADDRESS_CLAMP (default) CL_ADDRESS_NONE |
| CL_SAMPLER_FILTER_MODE | CL_FILTER_NEAREST (default) CL_FILTER_LINEAR |

```
const sampler_t s = CLK_NORMALIZED_COORDS_FALSE | CLK_ADDRESS_CLAMP_TO_EDGE | CLK_FILTER_LINEAR;
```

Please note the different symbolic constants that have to be used in this case.

OpenCL provides a collection of read_image* and write_image* functions for handling device-side image I/O. The former require the use of a sampler, while the latter work only with integer pixel coordinates.

For example, the following function returns an array of four signed 32-bit integers corresponding to the four color/channel components of a pixel:

```
int4 read_imagef(
    read_only image2d_t image, // Image object reference (IN)
    sampler_t sampler, // Sampler reference (IN)
    int2 coord // Pixel coordinates (x-y) (IN)
);
```

The int4 type corresponds to a four-element array of integers, int2 to a two-element array, etc.

The coord parameter has to be a type matching the kind of image read or written. So for 1D images it should be a scalar (int or float), for 2D images it has to be an int2 or float2, and for 3D images it has to be an int4 or float4, with the last element of the vector ignored.

The int4, float2, etc. data types can be used inside kernel code. In the host code the equivalent OpenCL-supplied types are cl_int4, cl_float2, etc., as defined in the cl_platform.h header file. The OpenCL-defined vector data types can be any of cl_char<n>, cl_short<n>, cl_int<n>, cl_long<n>, cl_float<n>, and cl_double<n> (as well as the unsigned variants of the integer types), where n can be 2, 3, 4, 8, or 16.

The individual components of a vector type can be accessed by treating them as fields in a structure. The field names can be .xyzw (for up to four components), .rgba (for up to four components in OpenCL 3.0), or .s[x], with x being an integer from 0 up to n-1. For example:
