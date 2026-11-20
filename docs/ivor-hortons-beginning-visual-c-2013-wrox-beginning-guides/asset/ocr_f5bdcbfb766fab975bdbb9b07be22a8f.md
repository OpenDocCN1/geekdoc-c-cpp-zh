The way in which logical coordinates are transformed to device coordinates in the MM_ISOTROPIC and MM_ANISOTROPIC mapping modes is dependent on the following parameters that you can set:

| PARAMETER | DESCRIPTION |
| :--- | :--- |
| Window Origin | The logical coordinates of the upper-left corner of the window. You set this by calling CDC::SetWindowOrg(). For example, calling SetWindowOrg(50, 50) sets the window origin at the point (50,50). |
| Window Extent | The size of the window specified in logical coordinates. You set this by calling CDC::SetWindowExt(). For example, calling SetWindowExt(250, 350) sets the window extent 250 in the x-direction and 350 in the y-direction. |
| Viewport Origin | The coordinates of the upper-left corner of the window in device coordinates (pixels). You set this by calling CDC::SetViewportOrg(). For example, calling SetViewportOrg(10, 10) sets the viewport origin at the point (10,10). |
| Viewport Extent | The size of the viewport in device coordinates (pixels). You set this by calling CDC::SetViewportExt(). For example, calling SetViewportExt(150, 150) sets the viewport extent to 150 in both the x-direction and y-direction. |

The viewport referred to here has no physical significance by itself; it only has meaning in relation to the window extent. The viewport extent together with the window extent determines how coordinates are transformed from logical coordinates to device coordinates. To put it another way, the SetWindowOrg() and SetViewportOrg() functions define corresponding rectangles that determine the transformation between logical coordinates and device coordinates. When you call SetWindowExt(), you are defining a rectangle in logical coordinates that corresponds to the rectangle in device coordinates that you define when you call SetViewportExt().

The formulae used by Windows to convert from logical coordinates to device coordinates are:

```
X_Device = (X_Logical - X_WindowOrigin) × X_ViewportExtent / X_WindowExtent + X_ViewportOrigin
Y_Device = (Y_Logical - Y_WindowOrigin) × Y_ViewportExtent / Y_WindowExtent + Y_ViewportOrigin
```