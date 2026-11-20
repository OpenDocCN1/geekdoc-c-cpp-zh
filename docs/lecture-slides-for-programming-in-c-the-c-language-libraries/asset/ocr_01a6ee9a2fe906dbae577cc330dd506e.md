# Rendering Pipeline and Shaders

![](bbox=[0.15, 0.15, 0.85, 0.33])

+   - each type of shader performs distinct task within rendering pipeline

+   - vertex shader (which is associated with vertex processor block) provides any last geometric transformation of vertices before being fed to remainder of rendering pipeline

+   - geometry shader (which is associated with vertex processor block) generates actual primitives to be rendered based on primitives received from previous pipeline stage

+   - fragment shader (which is associated with fragment processor block) provides color to each pixel in framebuffer