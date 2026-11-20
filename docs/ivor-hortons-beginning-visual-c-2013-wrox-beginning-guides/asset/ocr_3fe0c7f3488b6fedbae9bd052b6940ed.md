Of course, you must not forget to add the m_Scale data member to the definition of CSketchView, so add the following line at the end of the other protected data members in the class definition:

```
int m_Scale (1); // Current view scale
```

This defines the m_Scale member and initializes it to 1. This results in a view always starting out with a scale of 1 to 1. That's all you need to get the scale dialog and its spin control operational. You can build and run Sketcher to give it a trial spin before you add the code to use a view scale factor in the drawing process.

# USING THE SCALE FACTOR

Scaling with Windows usually involves using one of the scalable mapping modes, MM_ISOTROPIC or MM_ANISOTROPIC. By using one of these mapping modes you can get Windows to do most of the work. Unfortunately, it's not as simple as just changing the mapping mode, because neither is supported by CScrollView. If you can get around that, however, you're home and dry. You'll use MM_ANISOTROPIC for reasons that you'll see in a moment, so let's first understand what's involved in using this mapping mode.

# Scalable Mapping Modes

There are two mapping modes that allow the mapping between logical coordinates and device coordinates to be altered, and these are the MM_ISOTROPIC and MM_ANISOTROPIC modes. The MM_ISOTROPIC mode forces the scaling factor for both the x- and y-axes to be the same, which has the advantage that your circles will always be circles. The disadvantage is that you can't map a document to fit into a rectangle of a different aspect ratio. The MM_ANISOTROPIC mode, on the other hand, permits scaling of each axis independently. Because it's a more flexible mode of the two, you'll use MM_ANISOTROPIC for scaling operations in Sketcher.

Just to remind you:

+   Logical coordinates (also referred to as page coordinates) are determined by the mapping mode. For example, the MM_LOENGLISH mapping mode has logical coordinates in units of 0.01 inch, with the origin in the upper-left corner of the client area, and the positive y-axis direction running from bottom to top. These are used by the device context drawing functions.

+   Device coordinates (also referred to as client coordinates in a window) are measured in pixels in the case of a window, with the origin at the upper-left corner of the client area, and with the positive y-axis direction from top to bottom. These are used outside a device context — for example, for defining the position of the cursor in mouse message handlers.

+   Screen coordinates are measured in pixels and have the origin at the upper-left corner of the screen, with the positive y-axis direction from top to bottom. These are used for getting or setting the cursor position.