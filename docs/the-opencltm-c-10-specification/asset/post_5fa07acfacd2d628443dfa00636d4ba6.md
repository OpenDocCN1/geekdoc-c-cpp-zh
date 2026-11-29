
image_channel_type values not specified in the description above are undefined.

The image::sample functions that take an image object where T is a signed integer type can only be used with image objects created with:

- image_channel_type::sint8,
- image_channel_type::sint16 and
- image_channel_type::sint32.

If the image_channel_type is not one of the above values, the values returned by image::sample are undefined.

The image::sample functions that take an image object where T is an unsigned integer type can only be used with image objects created with:

- image_channel_type::uint8,
- image_channel_type::uint16 and
- image_channel_type::uint32.

If the image_channel_type is not one of the above values, the values returned by image::sample are undefined.

## image::read

```cpp
element_type image::read(integer_coord coord) const noexcept;
```

Reads a color value from non-multisample image without sampler and integral coordinates. If the cl_khr_mipmap_image extension is present, may also perform reads from mipmap layer 0.

The image read function behaves exactly as the corresponding image sample function using a sampler that has filter mode set to filtering_mode::nearest, normalized coordinates set to normalized_coordinates::unnormalized and addressing mode set to addressing_mode::none. There is one exception for cases where the image sample type is image_channel_type::fp32. In this exceptional case, when channel data values are denormalized, the image read function may return the denormalized data, while the sample function may flush denormalized channel data values to zero. The coordinates must be between 0 and image size in that dimension non-inclusive.

Based on the parameters with which image was created on host side the function will return different ranges of values

- returns floating-point values in the range [0.0, 1.0] for image objects created with image_channel_type set to one of the pre-defined packed formats or image_channel_type::unorm_int8 or image_channel_type::unorm_int16.
- returns floating-point values in the range [-1.0, 1.0] for image objects created with image_channel_type::snorm_int8 or image_channel_type::snorm_int16.
- returns floating-point values for image objects created with image_channel_type::float16 or image_channel_type::float32.

Values returned by `image::read` where `T` is a floating-point type for image objects with `image_channel_type` values not specified in the description above are undefined.

The `image::read` functions that take an image object where `T` is a signed integer type can only be used with image objects created with:

- `image_channel_type::sint8`,
- `image_channel_type::sint16` and
- `image_channel_type::sint32`.

If the `image_channel_type` is not one of the above values, the values returned by `image::read` are undefined.

The `image::read` functions that take an image object where `T` is an unsigned integer type can only be used with image objects created with `image_channel_type` set to one of the following values:

- `image_channel_type::uint8`,
- `image_channel_type::uint16` and
- `image_channel_type::uint32`.

If the `image_channel_type` is not one of the above values, the values returned by `image::read` are undefined.

```
element_type image::read(integer_coord coord, int sample) noexcept;
```

Use the coordinate and sample to do an element lookup in the image object. Method is only available in the MSAA image types, and if the `cl_khr_gl_msaa_sharing` and `cl_khr_gl_depth_images` extensions are enabled.

When a multisample image is accessed in a kernel, the access takes one vector of integers describing which pixel to fetch and an integer corresponding to the sample numbers describing which sample within the pixel to fetch. `sample` identifies the sample position in the multi-sample image.

For best performance, we recommend that sample be a literal value so it is known at compile time and the OpenCL compiler can perform appropriate optimizations for multisample reads on the device.

No standard sampling instructions are allowed on the multisample image. Accessing a coordinate outside the image and/or a sample that is outside the number of samples associated with each pixel in the image is undefined.

## image::write

```
void image::write(integer_coord coord, element_type color) noexcept;
```

Writes a color value to location specified by coordinates from non-multisample image. If the `cl_khr_mipmap_image_writes` extension is present, may also perform writes to mipmap layer 0. The coordinates must be between 0 and image size in that dimension non-inclusive.

Based on the parameters with which image was created on host side the function will perform appropriate data format conversions before writing a color value.

```cpp
void image::write(integer_coord coord, element_type color, int lod) noexcept;
```

Writes a color value to location specified by coordinates and lod from mipmap image. The coordinates must be between 0 and image size in that dimension non-inclusive.

Method is present if the `cl_khr_mipmap_image` extension is enabled.

Based on the parameters with which image was created on host side the function will perform appropriate data format conversions before writing a color value.

The `image::write` functions that take an image object where `T` is a floating-point type can only be used with image objects created with `image_channel_type` set to one of the pre-defined packed formats or set to:

- `image_channel_type::snorm_int8`
- `image_channel_type::unorm_int8`
- `image_channel_type::snorm_int16`
- `image_channel_type::unorm_int16`
- `image_channel_type::float16`
- `image_channel_type::float32`

The `image::write` functions that take an image object where `T` is a signed integer type can only be used with image objects created with:

- `image_channel_type::sint8`
- `image_channel_type::sint16`
- `image_channel_type::sint32`

The `image::write` functions that take an image object where `T` is an unsigned integer type can only be used with image objects created with:

- `image_channel_type::uint8`
- `image_channel_type::uint16`
- `image_channel_type::uint32`

The behavior of `image::write` for image objects created with `image_channel_type` values not specified in the description above is undefined.

## image::operator[]

```cpp
pixel operator[](integer_coord coord) noexcept;

pixel operator[](integer_coord coord) const noexcept;
```

Creates a pixel which can be used to read and/or write operation(s). It depends on `image_access` specified in the image.

The pixel stores a reference to image and coordinates. This operation can consume more private memory than `image::read` and `image::write` methods. It can also negatively impact performance.

### image::pixel::operator element_type

```cpp
element_type pixel::operator element_type() const noexcept;
```

Reads a color value from non-multisample image without sampler and integral coordinates specified in pixel. If the `cl_khr_mipmap_image` extension is present, may also perform reads from mipmap layer 0.

This function is similar to `image::read` method. Please refer to description of this method for more details.

### image::pixel::operator=

```cpp
pixel & pixel::operator=(element_type color) noexcept;
```

Writes a color value to location specified by coordinates in pixel from non-multisample image. If the `cl_khr_mipmap_image_writes` extension is present, may also perform writes to mipmap layer 0. The coordinates specified in pixel must be between 0 and image size in that dimension non-inclusive.

Based on the parameters with which image was created on host side the function will perform appropriate data format conversions before writing a color value.

This function is similar to `image::write` method. Please refer to description of this method for more details.

### image::width

```cpp
int width() const noexcept;
```

Returns width of the image.

```cpp
int width(int lod) const noexcept;
```
