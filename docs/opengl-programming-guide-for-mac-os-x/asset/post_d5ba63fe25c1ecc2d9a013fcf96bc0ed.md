
Here's what the code does:

- 1. Gets the display ID of the main display.
- 2. Maps a display ID to an OpenGL mask.
- 3. Fills a pixel format attributes array with the display mask attribute and the mask value.
- 4. Saves the current context so that it can be restored later.
- 5. Gets the pixel format object for the display. The numPixelFormats parameter specifies how many pixel formats are listed in the pixel format object.
- 6. Creates a context based on the first pixel format in the list supplied by the pixel format object. Only one renderer will be associated with this context.
    - In your application, you would need to iterate through all pixel formats for this display.
- 7. Destroys the pixel format object when it is no longer needed.
- 8. Sets the current context to the newly created, single-renderer context. Now you are ready to check for the functionality supported by the current renderer. See Listing 7-1 (page 74) for an example of functionality-checking code.
- 9. Destroys the context because it is no longer needed.
- 10. Restores the previously saved context as the current context, thus ensuring no intrusion upon the user.

## Guidelines for Code That Checks for Functionality

The guidelines in this section ensure that your functionality-checking code is thorough yet efficient.

- Don't rely on what's in a header file. A function declaration in a header file does not ensure that a feature is supported by the current renderer. Neither does linking against a stub library that exports a function.
- Make sure that a renderer is attached to a valid rendering context before you check the functionality of that renderer.
- Check the API version or the extension name string for the current renderer before you issue OpenGL commands.
- Check only once per renderer. After you've determined that the current renderer supports an OpenGL command, you don't need to check for that functionality again for that renderer.
- Make sure that you are aware of whether a feature is being used as part of the Core OpenGL API or as an extension. When a feature is implemented both as part of the core OpenGL API and as an extension, it uses different constants and function names.

## OpenGL Renderer Implementation-Dependent Values

The OpenGL specification defines implementation-dependent values that define the limits of what an OpenGL implementation is capable of. For example, the maximum size of a texture and the number of texture units are both implementation-dependent values that an application is expected to check. Each of these values provides a minimum value that all conforming OpenGL implementations are expected to support. If your application's usage exceeds these minimums, it must check the limit first, and fail gracefully if the implementation cannot provide the limit desired. Your application may need to load smaller textures, disable a rendering feature, or choose a different implementation.

Although the specification provides a comprehensive list of these limitations, a few stand out in most OpenGL applications. Table 7-1 lists values that applications should test if they require more than the minimum values in the specification.

| | |
| - | - |
| Maximum size of the texture | GL_MAX_TEXTURE_SIZE |
| Number of depth buffer planes | GL_DEPTH_BITS |
| Number of stencil buffer planes | GL_STENCIL_BITS |

The limit on the size and complexity of your shaders is a key area you need to test. All graphics hardware supports limited memory to pass attributes into the vertex and fragment shaders. Your application must either keep its usage below the minimums as defined in the specification, or it must check the shader limitations documented in Table 7-2 and choose shaders that are within those limits.

| | |
| - | - |
| Maximum number of vertex attributes | GL_MAX_VERTEX_ATTRIBS |
| Maximum number of uniform vertex vectors | GL_MAX_VERTEX_UNIFORM_COMPONENTS |
| Maximum number of uniform fragment vectors | GL_MAX_FRAGMENT_UNIFORM_COMPONENTS |
| Maximum number of varying vectors | GL_MAX_VARYING_FLOATS |
| Maximum number of texture units usable in a vertex shader | GL_MAX_VERTEX_TEXTURE_IMAGE_UNITS |
| Maximum number of texture units usable in a fragment shader | GL_MAX_TEXTURE_IMAGE_UNITS |

## CHAPTER 7

## Determining the OpenGL Capabilities Supported by the Renderer

## OpenGL Application Design Strategies

OpenGL performs many complex operations—transformations, lighting, clipping, texturing, environmental effects, and so on—on large data sets. The size of your data and the complexity of the calculations performed on it can impact performance, making your stellar 3D graphics shine less brightly than you’d like. Whether your application is a game using OpenGL to provide immersive real-time images to the user or an image processing application more concerned with image quality, use the information in this chapter to help you design your application.

## Visualizing OpenGL

The most common way to visualize OpenGL is as a graphics pipeline, as shown in Figure 8-1 (page 80). Your application sends vertex and image data, configuration and state changes, and rendering commands to OpenGL. Vertices are processed, assembled into primitives, and rasterized into fragments. Each fragment is calculated and merged into the framebuffer. The pipeline model is useful for identifying exactly what work your application must perform to generate the results you want. OpenGL allows you to customize each stage of the graphics pipeline, either through customized shader programs or by configuring a fixed-function pipeline through OpenGL function calls.

In most implementations, each pipeline stage can act in parallel with the others. This is a key point. If any one pipeline stage performs too much work, then the other stages sit idle waiting for it to complete. Your design should balance the work performed in each pipeline stage to the capabilities of the renderer. When you tune your application’s performance, the first step is usually to determine which stage the application is bottlenecked in, and why.

![](img/ba609b5db0c9a3d72a83f052078e6400_79_0.png)

Another way to visualize OpenGL is as a client-server architecture, as shown in Figure 8-2 (page 81), OpenGL state changes, texture and vertex data, and rendering commands must all travel from the application to the OpenGL client. The client transforms these items so that the graphics hardware can understand them, and then forwards them to the GPU. Not only do these transformations add overhead, but the bandwidth between the CPU and the graphics hardware is often lower than other parts of the system.

To achieve great performance, an application must reduce the frequency of calls they make to OpenGL, minimize the transformation overhead, and carefully manage the flow of data between the application and the graphics hardware. For example, OpenGL provides mechanisms that allow some kinds of data to be cached in dedicated graphics memory. Caching reusable data in graphics memory reduces the overhead of transmitting data to the graphics hardware.

## Figure 8-2 OpenGL client-server architecture

![](img/ba609b5db0c9a3d72a83f052078e6400_80_0.png)

## Designing a High-Performance OpenGL Application

To summarize, a well-designed OpenGL application needs to:

- Exploit parallelism in the OpenGL pipeline.
- Manage data flow between the application and the graphics hardware.

Figure 8-3 shows a suggested process flow for an application that uses OpenGL to perform animation to the display.

## Figure 8-3 Application model for managing resources

![](img/ba609b5db0c9a3d72a83f052078e6400_81_0.png)

When the application launches, it creates and initializes any static resources it intends to use in the renderer, encapsulating those resources into OpenGL objects where possible. The goal is to create any object that can remain unchanged for the runtime of the application. This trades increased initialization time for better rendering performance. Ideally, complex commands or batches of state changes should be replaced with OpenGL objects that can be switched in with a single function call. For example, configuring the fixed-function pipeline can take dozens of function calls. Replace it with a graphics shader that is compiled at initialization time, and you can switch to a different program with a single function call. In particular, OpenGL objects that are expensive to create or modify should be created as static objects.

The rendering loop processes all of the items you intend to render to the OpenGL context, then swaps the buffers to display the results to the user. In an animated scene, some data needs to be updated for every frame. In the inner rendering loop shown in Figure 8-3, the application alternates between updating rendering resources (possibly creating or modifying OpenGL objects in the process) and submitting rendering commands that use those resources. The goal of this inner loop is to balance the workload so that the CPU and GPU are working in parallel, without blocking each other by using the same resources simultaneously.

A goal for the inner loop is to avoid copying data back from the graphics processor to the CPU. Operations that require the CPU to read results back from the graphics hardware are sometimes necessary, but in general reading back results should be used sparingly. If those results are also used to render the current frame, as shown in the middle rendering loop, this can be very slow. Copying data from the GPU to the CPU often requires that some or all previously submitted drawing commands have completed.

After the application submits all drawing commands needed in the frame, it presents the results to the screen. Alternatively, a noninteractive application might read the final image back to the CPU, but this is also slower than presenting results to the screen. This step should be performed only for results that must be read back to the application. For example, you might copy the image in the back buffer to save it to disk.
