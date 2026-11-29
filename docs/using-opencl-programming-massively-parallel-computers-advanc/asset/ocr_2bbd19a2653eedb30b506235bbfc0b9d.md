```
void createTextureObject(GLuint *texture, int w, int h) {
    glGenTextures(1, texture);
    glBindTexture(GL_TEXTURE_2D, *texture);
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA8, w, h, 0, GL_RGBA, GL_UNSIGNED_BYTE,
        NULL);
}
```

# Listing 3.80: Creation of an OpenGL texture object along with its setup

the same as the number of pixels. In fact, for this example, the default alignment will also work well because the image size is 512 x 512 – that is, divisible by 4.

```
void glGenTextures ( GLsizei n, GLuint *textures );
```

This function generates texture names.

```
void glBindTexture(GLenum target, GLuint texture );
```

This function binds a named texture to a texturing target.

```
void glPixelStorei ( GLenum pname, GLint param );
```

This function sets pixel storage modes.

```
void glTexParameteri ( GLenum target, GLenum pname, GLint param );
```

This function sets texture parameters.

The function glTexParameteri configures the texture options that are not related to the physical store of the data. The texture filter must be set in order to display the texture properly. This is because of OpenGL specification [21]. This filter is responsible for interpolation of pixels from the texture. GL_LINEAR means that the filter will interpolate linearly. The other option is GL_NEAREST, which would select just the nearest pixel value. There are also options for mipmapped textures, but this is not the topic of the current discussion.

The last step is to create the storage space for the texture. This is done using the function glTexParameteri. This function allocates memory for the texture and sets the storage method. GL_RGBA8 means that the texture will be stored as red, green,