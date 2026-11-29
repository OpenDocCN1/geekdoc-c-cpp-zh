+   - Images of dimension 2 (`image_dim::image_2d`) have all methods of 1 dimensional images and

```
```cpp
int height(int lod) const noexcept;
```
```

+   - Images of dimension 3 (`image_dim::image_3d`) have all methods of 2 dimensional images and

```
```cpp
int depth(int lod) const noexcept;
```
```

+   - Arrayed images have additional method

```
```cpp
int array_size(int lod) const noexcept;
```
```

If the `cl_khr_gl_msaa_sharing` and `cl_khr_gl_depth_images` extensions are enabled, then the following methods are also present:

+   - Images of dimension 2D (`image_dim::image_2d`) have method:

```
```cpp
int num_samples() const noexcept;
```
```

The following table describes the `image_dim_num` trait that return a number of dimensions based on `image_dim` parameter.

*Table 11. Image_dim_num trait*

| Template | Value |
|---|---|
| `template <image_dim Dim> struct image_dim_num;` | If Dim is `image_dim::image_1d` or `image_dim::image_buffer`, image dimension is 1.<br>If Dim is `image_dim::image_2d`, image dimension is 2.<br>If Dim is `image_dim::image_3d`, image dimension is 3. |

# ### 3.11.6. Image access