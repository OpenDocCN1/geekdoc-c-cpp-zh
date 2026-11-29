```
typedef struct TextureBufferShared {
    int width, height;
    GLuint gl_texture_id;
    GLuint gl_buffer_id;
    cl_mem cl_tex_buffer;
} TextureBufferShared;

cl_mem inputPicture;
TextureBufferShared myTexture;
```

Listing 3.77: Global variables and types for storing textures and buffers. The C source code

```
typedef struct TextureBufferShared {
    int width, height;
    GLuint gl_texture_id;
    GLuint gl_buffer_id;
    cl::Memory cl_tex_buffer;
} TextureBufferShared;

cl::Buffer inputPicture;
TextureBufferShared myTexture;
```

Listing 3.78: Global variables and types for storing textures and buffers. The C++ source code

PBOs can share the same memory region as the OpenCL global memory. This allows for the usage of PBOs by the OpenCL program.

In order to display a PBO as a texture, the texture of the same size must be created. Before displaying such a texture, OpenGL must be instructed to bind the PBO as a pixel source for the texture.

To sum up: The objects needed for full cooperation between OpenGL and OpenCL are:

+   - Pixel buffer object - the buffer that will be visible for OpenGL and will store image data.
+   - OpenGL texture - this object is directly used by OpenGL and its source can be bound to the PBO.
+   - OpenCL buffer – created in such a special way that it will use the same memory region as the PBO.

These three objects can be grouped for convenience, and it is done in this way in the example. The global variables and the type for grouping these three objects together are presented in listings 3.77 and 3.78 for C and C++.

These example parts define the TextureBufferShared type that groups texture, PBO and OpenCL memory objects. The objects defined in myTexture will be used as an output of the lens effect filter. In these listings, there is also a defined