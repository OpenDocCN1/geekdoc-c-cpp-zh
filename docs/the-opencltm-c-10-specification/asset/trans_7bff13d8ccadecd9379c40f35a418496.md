

### 3.11.5. 图像维度

图像类型根据其维度和是否为数组形式，提供不同的方法集合。

- 一维图像（`image_dim::image_1d` 和 `image_dim::image_buffer`）具有方法：
  ```cpp
  int width() const noexcept;
  ```

- 二维图像（`image_dim::image_2d`）具有一维图像的所有方法，以及
  ```cpp
  int height() const noexcept;
  ```

- 三维图像（`image_dim::image_3d`）具有二维图像的所有方法，以及
  ```cpp
  int depth() const noexcept;
  ```

- 数组图像具有额外的方法
  ```cpp
  int array_size() const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image` 或 `cl_khr_mipmap_image_writes` 扩展，则还存在以下方法：

- 一维图像（`image_dim::image_1d` 和 `image_dim::image_buffer`）具有方法：
  ```cpp
  int width(int lod) const noexcept;
  ```

- 二维图像（`image_dim::image_2d`）具有一维图像的所有方法，以及
  ```cpp
  int height(int lod) const noexcept;
  ```

- 三维图像（`image_dim::image_3d`）具有二维图像的所有方法，以及
  ```cpp
  int depth(int lod) const noexcept;
  ```

- 数组图像具有额外的方法
  ```cpp
  int array_size(int lod) const noexcept;
  ```

如果启用了 `cl_khr_gl_msaa_sharing` 和 `cl_khr_gl_depth_images` 扩展，则还存在以下方法：

- 二维图像（`image_dim::image_2d`）具有方法：
  ```cpp
  int num_samples() const noexcept;
  ```

下表描述了 `image_dim_num` trait，它根据 `image_dim` 参数返回维度数。

*表 11. image_dim_num trait*

| 模板 | 值 |
|---|---|
| `template <image_dim Dim> struct image_dim_num;` | 如果 Dim 为 `image_dim::image_1d` 或 `image_dim::image_buffer`，则图像维度为 1。<br>如果 Dim 为 `image_dim::image_2d`，则图像维度为 2。<br>如果 Dim 为 `image_dim::image_3d`，则图像维度为 3。 |

### 3.11.6. 图像访问

非多重采样图像模板类的特化根据各自的访问参数提供不同的方法集合。

- 以 `image_access::read` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  pixel image::operator[](integer_coord coord) const noexcept;

  element_type image::pixel::operator element_type() const noexcept;
  ```

- 以 `image_access::write` 指定的图像提供额外的方法：
  ```cpp
  void image::write(integer_coord coord, element_type color) noexcept;

  image::pixel image::operator[](integer_coord coord) noexcept;

  image::pixel & image::pixel::operator=(element_type color) noexcept;
  ```

- 以 `image_access::read_write` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  void image::write(integer_coord coord, element_type color) noexcept;

  image::pixel image::operator[](integer_coord coord) noexcept;

  element_type image::pixel::operator element_type() const noexcept;

  image::pixel & image::pixel::operator=(element_type color) noexcept;
  ```

- 以 `image_access::sample` 指定的图像提供额外的方法：
  ```cpp
  element_type image::read(integer_coord coord) const noexcept;

  element_type image::sample(const sampler &s,
                             integer_coord coord) const noexcept;

  element_type image::sample(const sampler &s, float_coord coord) const noexcept;

  image::pixel image::operator[](integer_coord coord) const noexcept;

  element_type image::pixel::operator element_type() const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image` 扩展，则非多重采样图像类型会添加以下方法：

- 以 `image_access::sample` 指定的图像提供额外的方法：
  ```cpp
  element_type image::sample(const sampler &s, float_coord coord,
                             float lod) const noexcept;

  element_type image::sample(const sampler &s, float_coord coord,
                             gradient_coord gradient_x,
                             gradient_coord gradient_y) const noexcept;
  ```

如果启用了 `cl_khr_mipmap_image_writes` 扩展，则非多重采样图像类型会添加以下方法：

- 以 `image_access::write` 指定的图像提供额外的方法：
  ```cpp
  void image::write(integer_coord coord, element_type color, int lod) noexcept;
  ```

如果启用了 `cl_khr_gl_msaa_sharing` 和 `cl_khr_gl_depth_images` 扩展并且使用了多重采样图像类型，则可以使用以下方法：

- 以 `image_access::read` 指定的多重采样图像提供方法：
  ```cpp
  element_type image::read(integer_coord coord, int sample) noexcept;
  ```

### 3.11.7. 通用图像方法

每种图像类型都实现了一组通用方法：

```cpp
image_channel_type image::data_type() const noexcept;
image_channel_order image::order() const noexcept;
```

如果启用了 `cl_khr_mipmap_image` 或 `cl_khr_mipmap_image_writes` 扩展，则非多重采样图像类型中还存在以下方法：

```cpp
int image::miplevels() const noexcept;
```

其中 `image_channel_type` 和 `image_channel_order` 定义如下：

### 3.11.8. 其他图像方法

`image::sample`

```cpp
element_type image::sample(const sampler &s, float_coord coord) const noexcept;
```

使用采样器和浮点坐标从非多重采样图像中读取颜色值。

```cpp
element_type image::sample(const sampler &s, integer_coord coord) const noexcept;
```

使用采样器和整数坐标从非多重采样图像中读取颜色值。采样器必须使用设置为 `filtering_mode::nearest` 的过滤模式、归一化坐标，以及设置为 `addressing_mode::clamp_to_edge`、`addressing_mode::clamp`、`addressing_mode::none` 的寻址模式，否则返回的值是未定义的。

```cpp
element_type image::sample(const sampler &s, float_coord coord, float lod) const noexcept;
```

使用采样器和 `lod` 所指定的 mip 级别中的浮点坐标，从非多重采样图像中读取颜色值。如果启用了 `cl_khr_mipmap_image` 扩展，则非多重采样图像中存在该方法。

```cpp
element_type image::sample(const sampler &s, float_coord coord,
                           gradient_coord gradient_x,
                           gradient_coord gradient_y) const noexcept;
```

使用梯度来计算 lod，并使用坐标 `coord` 在计算出的 lod 所指定的 mip 级别中查找元素。如果启用了 `cl_khr_mipmap_image` 扩展，则存在该方法。

根据在主机端创建图像时所使用的参数，该函数将返回不同范围的值：

- 对于使用预定义打包格式之一或 `image_channel_type::unorm_int8` 或 `image_channel_type::unorm_int16` 作为 `image_channel_type` 创建的图像对象，返回 [0.0, 1.0] 范围内的浮点值。
- 对于使用 `image_channel_type::snorm_int8` 或 `image_channel_type::snorm_int16` 创建的图像对象，返回 [-1.0, 1.0] 范围内的浮点值。
- 对于使用 `image_channel_type::float16` 或 `image_channel_type::float32` 创建的图像对象，返回浮点值。

当 T 为浮点类型时，`image::sample` 返回的值，对于具有

