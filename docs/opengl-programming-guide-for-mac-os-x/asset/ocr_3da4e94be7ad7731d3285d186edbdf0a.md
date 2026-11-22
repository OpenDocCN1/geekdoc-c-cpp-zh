# Figure 6-1 A fixed size back buffer and variable size front buffer

![](bbox=[0.182, 0.133, 0.646, 0.458])

# Sharing Rendering Context Resources

A rendering context does not own the drawing objects attached to it, which leaves open the option for sharing. Rendering contexts can share resources and can be attached to the same drawable object (see Figure 6-2 (page 69)) or to different drawable objects (see Figure 6-3 (page 70)). You set up context sharing—either with more than one drawable object or with another context—at the time you create a rendering context.

Contexts can share object resources and their associated object state by indicating a shared context at context creation time. Shared contexts share all texture objects, display lists, vertex programs, fragment programs, and buffer objects created before and after sharing is initiated. The state of the objects is also shared but not other context state, such as current color, texture coordinate settings, matrix and lighting settings, rasterization state, and texture environment settings. You need to duplicate context state changes as required, but you need to set up individual objects only once.

# Figure 6-2 Shared contexts attached to the same drawable object

![](bbox=[0.176, 0.756, 0.335, 0.892])