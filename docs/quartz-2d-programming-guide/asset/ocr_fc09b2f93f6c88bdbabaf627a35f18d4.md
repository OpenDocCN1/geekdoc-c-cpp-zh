Figure 12-2 (page 164) shows the contents of the layer—the leaf—drawn repeatedly to the graphics context used to create the layer object. You can reuse the drawing that's in a layer as many times as you'd like before releasing the CGLayer object.

> Tip: Use transparency layers when you want to composite parts of a drawing to achieve such effects as shadowing a group of objects. (See “Transparency Layers” (page 125).) Use CGLayer objects when you want to draw offscreen or when you need to repeatedly draw the same thing.

# Drawing with a Layer

You need to perform the tasks described in the following section to draw using a CGLayer object:

+   1. “Create a CGLayer Object Initialized with an Existing Graphics Context” (page 165)
+   2. “Get a Graphics Context for the Layer” (page 165)
+   3. “Draw to the CGLayer Graphics Context” (page 166)
+   4. “Draw the Layer to the Destination Graphics Context” (page 166)

See “Example: Using Multiple CGLayer Objects to Draw a Flag” (page 167) for a detailed code example.

# Create a CGLayer Object Initialized with an Existing Graphics Context

The function CGLayerCreateWithContext returns a layer that is initialized with an existing graphics context. The layer inherits all the characteristics of the graphics context, including the color space, size, resolution, and pixel format. Later, when you draw the layer to a destination, Quartz automatically color matches the layer to the destination context.

The function CGLayerCreateWithContext takes three parameters:

+   * The graphics context to create the layer from. Typically you pass a window graphics context so that you can later draw the layer onscreen.
+   * The size of the layer relative to the graphics context. The layer can be the same size as the graphics context or smaller. If you need to retrieve the layer size later, you can call the function CGLayerGetSize.
+   * An auxiliary dictionary. This parameter is currently unused, so pass NULL.

# Get a Graphics Context for the Layer

Quartz always draws to a graphics context. Now that you have a layer, you must create a graphics context associated with the layer. Anything you draw into the layer graphics context is part of the layer.

The function CGLayerGetContext takes a layer as a parameter and returns a graphics context associated with the layer.