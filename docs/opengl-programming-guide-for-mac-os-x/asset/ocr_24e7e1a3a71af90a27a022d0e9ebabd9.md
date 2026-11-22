> Important: Although you can perform these queries at any time, keep in mind that such queries force an internal state validation, which can impact performance. For best performance, do not use these queries inside your drawing loop. Instead, perform the queries once at initialization or context setup time to determine whether OpenGL is using the CPU or the GPU for processing, and then act appropriately in your drawing loop.

# Listing 6-5 Using CGL to check whether the GPU is processing vertices and fragments

```
BOOL gpuProcessing;
GLint fragmentGPUProcessing, vertexGPUProcessing;
CGLGetParameter(CGLGetCurrentContext(), kCGLCPGPUFragmentProcessing,
&fragmentGPUProcessing);
CGLGetParameter(CGLGetCurrentContext(), kCGLCPGPUVertexProcessing,
&vertexGPUProcessing);
gpuProcessing = (fragmentGPUProcessing && vertexGPUProcessing) ? YES : NO;
```

# Controlling the Back Buffer Size

Normally, the back buffer is the same size as the window or view that it’s drawn into, and it changes size when the window or view changes size. For a window whose size is 720xpixels, the OpenGL back buffer is sized to match. If the window grows to 1024x768 pixels, for example, then the back buffer is resized as well. If you do not want this behavior, use the back buffer size control parameter.

Using this parameter fixes the size of the back buffer and lets the system scale the image automatically when it moves the data to a variable size buffer (see Figure 6-1). The size of the back buffer remains fixed at the size that you set up regardless of whether the image is resized to display larger onscreen.

You can use the following constants to specify that you are setting the surface backing size:

+   If you are using the CGL API, use kCGLPSSurfaceBackingSize, as shown in Listing 6-6.

# Listing 6-6 Using CGL to set up back buffer size control

```
GLint dim[2] = {720, 480};
// ctx must be a valid context
CGLSetParameter(ctx, kCGLPSSurfaceBackingSize, dim);
CGLEnable (ctx, kCGLCESurfaceBackingSize);
```