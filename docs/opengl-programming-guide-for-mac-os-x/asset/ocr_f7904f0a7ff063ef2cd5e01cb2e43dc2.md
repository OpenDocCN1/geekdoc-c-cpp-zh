framebuffer is set to an unused framebuffer object name.

On return, the framebuffer object is initialized to the state values described in the OpenGL specification for the framebuffer object extension. Each attachment point of the framebuffer is initialized to the attachment point state values described in the specification. The number of attachment points is equal to GL_MAX_COLOR_ATTACHMENTS_EXT plus 2 (for depth and stencil attachment points).

Whenever a framebuffer object is bound, drawing commands are directed to it instead of being directed to the drawable associated with the rendering context.

+   5. Generate a texture name.

```
void glGenTextures(GLsizei n, GLuint *textures);
```

n is the number of texture object names that you want to create.

On return, *textures points to the generated names.

+   6. Bind the texture name to a texture target.

```
void glBindTexture(GLenum target, GLuint texture);
```

target is the type of texture to bind.

texture is the texture name you just created.

+   7. Set up the texture environment and parameters.

+   8. Define the texture by calling the appropriate OpenGL function to specify the target, level of detail, internal format, dimensions, border, pixel data format, and texture data storage.

+   9. Attach the texture to the framebuffer by calling the following function:

```
void glFramebufferTexture2DEXT (GLenum target, GLenum attachment, GLenum textarget, GLuint texture, GLint level);
```

target must be GL_FRAMEBUFFER_EXT.

attachment must be one of the attachment points of the framebuffer: GL_STENCIL_ATTACHMENT_EXT, GL_DEPTH_ATTACHMENT_EXT, or GL_COLOR_ATTACHMENTn_EXT, where n is a number from 0 to GL_MAX_COLOR_ATTACHMENTS_EXT-1.

textarget is the texture target.

texture is an existing texture object.

level is the mipmap level of the texture image to attach to the framebuffer.

+   10. Check to make sure that the framebuffer is complete by calling the following function:

```
GLenum glCheckFramebufferStatusEXT(GLenum target);
```

target must be the constant GL_FRAMEBUFFER_EXT.