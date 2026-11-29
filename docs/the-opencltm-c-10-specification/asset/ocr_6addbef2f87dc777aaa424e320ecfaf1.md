If the sampler is specified as using unnormalized coordinates (floating-point or integer coordinates), filter mode set to `filtering_mode::nearest` and addressing mode set to one of the following modes - `addressing_mode::none`, `addressing_mode::clamp_to_edge` or `addressing_mode::clamp`, the location of the image element in the image given by (i, j, k) will be computed without any loss of precision. For all other sampler combinations of normalized or unnormalized coordinates, filter and addressing modes, the relative error or precision of the addressing mode calculations and the image filter operation are not defined by this revision of the OpenCL specification. To ensure a minimum precision of image addressing and filter calculations across any OpenCL device, for these sampler combinations, developers should unnormalize the image coordinate in the kernel and implement the linear filter in the kernel with appropriate calls to `image::read` with a sampler that uses unnormalized coordinates, filter mode set to `filtering_mode::nearest`, addressing mode set to `addressing_mode::none`, `addressing_mode::clamp_to_edge` or `addressing_mode::clamp` and finally performing the interpolation of color values read from the image to generate the filtered color value.

# ## 5.3. Conversion Rules

In this section we discuss conversion rules that are applied when reading and writing images in a kernel.

# ### 5.3.1. Conversion rules for normalized integer

In this section we discuss converting normalized integer channel data types to half-precision and single-precision floating-point values and vice-versa.

# #### Converting normalized integer channel data types to half precision floating-point values

For images created with image channel data type of `CL_UNORM_INT8` and `CL_UNORM_INT16`, `image::read` will convert the channel values from an 8-bit or 16-bit unsigned integer to normalized half precision floating-point values in the range [0.0h ... 1.0h].

For images created with image channel data type of `CL_SNORM_INT8` and `CL_SNORM_INT16`, `image::read` will convert the channel values from an 8-bit or 16-bit signed integer to normalized half precision floating-point values in the range [-1.0h ... 1.0h].

These conversions are performed as follows:

+   - `CL_UNORM_INT8` (8-bit unsigned integer) → `half`
+   
+     normalized_half_value(x) = round_to_half(x / 255)
+   
+   - `CL_UNORM_INT101010` (10-bit unsigned integer) → `half`
+   
+     normalized_half_value(x) = round_to_half(x / 1023)
+   
+   - `CL_UNORM_INT16` (16-bit unsigned integer) → `half`