Returns width of the mip-level specified by lod.

Method is present in the non-multisample image types if the **cl_khr_mipmap_image** extension is enabled.

# **image::height**

```
int height() const noexcept;
```

Returns height of the image.

```
int height(int lod) const noexcept;
```

Returns height of the mip-level specified by lod.

Method is present in the non-multisample image types if the **cl_khr_mipmap_image** extension is enabled.

# **image::depth**

```
int depth() const noexcept;
```

Returns depth of the image.

```
int depth(int lod) const noexcept;
```

Returns depth of the mip-level specified by lod.

Method is present in the non-multisample image types if the **cl_khr_mipmap_image** extension is enabled.

# **image::array_size**

```
int array_size() const noexcept;
```

Returns size of the image array.

```
int array_size(int lod) const noexcept;
```

Returns size of the image array specified by lod.

Method is present in the non-multisample image types if the **cl_khr_mipmap_image** extension is enabled.