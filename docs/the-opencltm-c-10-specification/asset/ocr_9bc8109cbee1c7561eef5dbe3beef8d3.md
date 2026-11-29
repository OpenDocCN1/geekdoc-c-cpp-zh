```
```cpp
pixel operator[](integer_coord coord) noexcept;

pixel operator[](integer_coord coord) const noexcept;
```
```

Creates a pixel which can be used to read or/and write operation(s). It depends on `image_access` specified in the image.

The pixel stores a reference to image and coordinates. This operation can consume more private memory than `image::read` and `image::write` methods. It can also negatively impact performance.

# ### image::pixel::operator element_type

```
```cpp
element_type pixel::operator element_type() const noexcept;
```
```

Reads a color value from non-multisample image without sampler and integral coordinates specified in pixel. If the `cl_khr_mipmap_image` extension is present, may also perform reads from mipmap layer 0.

This function is similar to `image::read` method. Please refer to description of this method for more details.

# ### image::pixel::operator=

```
```cpp
pixel & pixel::operator=(element_type color) noexcept;
```
```

Writes a color value to location specified by coordinates in pixel from non-multisample image. If the `cl_khr_mipmap_image_writes` extension is present, may also perform writes to mipmap layer 0. The coordinates specified in pixel must be between 0 and image size in that dimension non inclusive.

Based on the parameters with which image was created on host side the function will perform appropriate data format conversions before writing a color value.

This function is similar to `image::write` method. Please refer to description of this method for more details.

# ### image::width

```
```cpp
int width() const noexcept;
```
```

Returns width of the image.

```
```cpp
int width(int lod) const noexcept;
```
```