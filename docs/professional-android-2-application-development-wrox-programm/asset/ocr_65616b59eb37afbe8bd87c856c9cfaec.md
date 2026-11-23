# Changing the Xfermode

Change a Paint's Xfermode to affect the way it paints new colors on top of what's already on the Canvas.

Under normal circumstances, painting on top of an existing drawing will layer the new shape on top. If the new Paint is fully opaque, it will totally obscure the paint underneath; if it's partially transparent, it will tint the colors underneath.

The following Xfermode subclasses let you change this behavior:

+   - AvoidXfermode Specifies a color and tolerance to force your Paint to avoid drawing over (or only draw over) it.

+   - PixelXorXfermode Applies a simple pixel XOR operation when covering existing colors.

+   - PorterDuffXfermode This is a very powerful transfer mode with which you can use any of the 16 Porter-Duff rules for image composition to control how the paint interacts with the existing canvas image.

To apply transfer modes, use the setXferMode method:

```
```
AvoidXfermode avoid = new AvoidXfermode(Color.BLUE, 10,
        AvoidXfermode.Mode.AVOID);
borderPen.setXfermode(avoid);
```
```

# Improving Paint Quality with Anti-Aliasing

When you create a new Paint object, you can pass in several flags that affect the way the Paint will be rendered. One of the most important is the ANTI_ALIAS_FLAG, which ensures that diagonal lines drawn with this paint are anti-aliased to give a smooth appearance (at the cost of performance).

Anti-aliasing is particularly important when drawing text, as anti-aliased text can be significantly easier to read. To create even smoother text effects, you can apply the SUBPIXEL_TEXT_FLAG, which will apply subpixel anti-aliasing.

You can also set both of these flags manually using the setSubpixelText and setAntiAlias methods:

```
```
myPaint.setSubpixelText(true);
myPaint.setAntiAlias(true);
```
```

# Canvas Drawing Best Practice

2D owner-draw operations tend to be expensive in terms of processor use; inefficient drawing routines can block the GUI thread and have a detrimental effect on application responsiveness. This is particularly true in a resource-constrained environment with a single, limited processor.

You need to be aware of the resource drain and CPU-cycle cost of your onDraw methods, to ensure you don't end up with an attractive application that's completely unresponsive.

A lot of techniques exist to help minimize the resource drain associated with owner-drawn controls. Rather than focus on general principles, I'll describe some Android specific considerations for