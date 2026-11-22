+   GL_ARB_pixel_buffer_object allows your application to use OpenGL buffer objects to manage texture and image data. As with vertex buffer objects, they allow your application to hint how a buffer is used and to decide when data is copied to OpenGL.

+   GL_APPLE_client_storage allows you to prevent OpenGL from copying your texture data into the client. Instead, OpenGL keeps the memory pointer you provided when creating the texture. Your application must keep the texture data at that location until the referencing OpenGL texture is deleted.

+   GL_APPLE_texture_range, along with a storage hint, either GL_STORAGE_CACHED_APPLE or GL_STORAGE_SHARED_APPLE, allows you to specify a single block of texture memory and manage it as you see fit.

+   GL_ARB_texture_rectangle provides support for non-power of two textures.

Here are some recommendations:

+   If your application requires optimal texture upload performance, use GL_APPLE_client_storage and GL_APPLE_texture_range together to manage your textures.

+   If your application requires optimal texture download performance, use pixel buffer objects.

+   If your application requires cross-platform techniques, use pixel buffer objects for both texture uploads and texture downloads.

+   Use GL_ARB_texture_rectangle when your source images are not aligned to a power-of-2 size.

The sections that follow describe the extensions and how to use them.

# Pixel Buffer Objects

Pixel buffer objects are a core feature of OpenGL 2.1 and also available through the GL_ARB_pixel_buffer_object extension. The procedure for setting up a pixel buffer object is almost identical to that of vertex buffer objects.

# Using Pixel Buffer Objects to Efficiently Load Textures

+   1. Call the function glGenBuffers to create a new name for a buffer object.

```
void glGenBuffers(sizei n, uint *buffers );
```

n is the number of buffers you wish to create identifiers for.

buffers specifies a pointer to memory to store the buffer names.

+   2. Call the function glBindBuffer to bind an unused name to a buffer object. After this call, the newly created buffer object is initialized with a memory buffer of size zero and a default state. (For the default setting, see the OpenGL specification for ARB_vertex_buffer_object.)

```
void glBindBuffer(GLenum target, GLuint buffer);
```

target should be be set to GL_PIXEL_UNPACK_BUFFER to use the buffer as the source of pixel data.