```
AnimationDrawable animation = (AnimationDrawable)image.getBackground();
animation.start();
```

# Advanced Canvas Drawing

You were introduced to the Canvas class in Chapter 4, where you learned how to create your own Views. The Canvas was also used in Chapter 8 to annotate Overlays for MapViews.

The concept of the canvas is a common metaphor used in graphics programming and generally consists of three basic drawing components:

+   - Canvas Supplies the draw methods that paint drawing primitives onto the underlying bitmap.
+   - Paint Also referred to as a “brush,” Paint lets you specify how a primitive is drawn on the bitmap.
+   - Bitmap Is the surface being drawn on.

Most of the advanced techniques described in this chapter involve variations and modifications to the Paint object that let you add depth and texture to otherwise flat raster drawings.

The Android drawing API supports translucency, gradient fills, rounded rectangles, and anti-aliasing. Unfortunately, owing to resource limitations, it does not yet support vector graphics; instead, it uses traditional raster-style repaints.

The result of this raster approach is improved efficiency, but changing a Paint object will not affect primitives that have already been drawn; it will affect only new elements.

> > If you’ve got a Windows development background, the two-dimensional (2D) drawing capabilities of Android are roughly equivalent to those available in GDI+.

# What Can You Draw?

The Canvas class wraps up the bitmap that’s used as a surface for your artistic endeavors; it also exposes the draw* methods used to implement your designs.

Without going into detail about each of the draw methods, the following list provides a taste of the primitives available:

+   - drawARGB/drawRGB/drawColor Fill the canvas with a single color.
+   - drawArc Draws an arc between two angles within an area bounded by a rectangle.
+   - drawBitmap Draws a bitmap on the Canvas. You can alter the appearance of the target bitmap by specifying a target size or using a matrix to transform it.
+   - drawBitmapMesh Draws a bitmap using a mesh that lets you manipulate the appearance of the target by moving points within it.
+   - drawCircle Draws a circle of a specified radius centered on a given point.