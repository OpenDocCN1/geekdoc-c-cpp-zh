+   The setPixelBuffer:cubeMapFace:mipMapLevel:currentVirtualScreen: method of the NSOpenGLContext class instructs the receiver to render into a pixel buffer.

+   The CGL function CGLSetPBuffer attaches a CGL rendering context to a pixel buffer.

+   5. Draw, as you normally would, using OpenGL.

# Using a Pixel Buffer as a Texture Source

Pixel buffers let you perform direct texturing without incurring the cost of extra copies. After drawing to a pixel buffer, you can create a texture by following these steps:

+   1. Generate a texture name by calling the OpenGL function glGenTextures.

+   2. Bind the named texture to a target by calling the OpenGL function glBindTexture.

+   3. Set the texture parameters by calling OpenGL function glTexEnvParameter.

+   4. Set up the pixel buffer as the source for the texture by calling one of the following Apple OpenGL functions:

+   The setTextureImageToPixelBuffer:colorBuffer: method of the NSOpenGLContext class attaches the image data in the pixel buffer to the texture object currently bound by the receiver.

+   The CGL function CGLTexImagePBuffer binds the contents of a CGL pixel buffer as the data source for a texture object.

The context that you attach to the pixel buffer is the target rendering context: the context that uses the pixel buffer as the source of the texture data. Each of these routines requires a source parameter, which is an OpenGL constant that specifies the source buffer to texture from. The source parameter must be a valid OpenGL buffer, such as GL_FRONT, GL_BACK, or GL_AUX0, and should be compatible with the buffer attributes used to create the OpenGL context associated with the pixel buffer. This means that the pixel buffer must possess the buffer in question for texturing to succeed. For example, if the buffer attribute used with the pixel buffer is only single buffered, then texturing from the GL_BACK buffer will fail.

If you modify content of any pixel buffer that contains mipmap levels, you must call the appropriate Apple OpenGL function again (setTextureImageToPixelBuffer:colorBuffer: or CGLTexImagePBuffer) before drawing with the pixel buffer to ensure that the content is synchronized with OpenGL. To synchronize the content of pixel buffers without mipmaps, simply rebind to the texture object using glBind.

+   5. Draw primitives using the appropriate texture coordinates. (See “The Red book”—OpenGL Programming Guide—for details.)

+   6. Call glFlush to cause all drawing commands to be executed.

+   7. When you no longer need the texture object, call the OpenGL function glDeleteTextures.

+   8. Set the current context to NULL using one of the Apple OpenGL routines: