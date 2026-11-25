```
CGContextSetRGBFillColor (myContext, 0, 0, 1, 1);
CGContextFillRect (myContext, CGRectMake (wd/3-75,ht/2-100,wd/4,ht/4));
CGColorRelease (myColor); // 13
CGColorSpaceRelease (myColorSpace); // 14
CGContextRestoreGState(myContext); // 15
}
```

Here's what the code does:

+   1. Takes three parameters—a graphics context and a width and height to use when constructing the rectangle.
+   2. Declares and creates a CGSize object that contains offset values for the shadow. These values specify a shadow offset 15 units to the left of the object and 20 units above the object.
+   3. Declares an array of color values. This example uses RGBA, but these values won’t take on any meaning until they are passed to Quartz along with a color space, which is necessary for Quartz to interpret the values correctly.
+   4. Declares storage for a color reference.
+   5. Declares storage for a color space reference.
+   6. Saves the current graphics state so that you can restore it later.
+   7. Sets a shadow to have the previously declared offset values and a blur value of 5, which indicates a soft shadow edge. The shadow will appear gray, having an RGBA value of {0, 0, 0, 1/3}.
+   8. The next two lines of code draw the rectangle on the right side of Figure 7-3 (page 103). You replace these lines with your own drawing code.
+   9. Creates a device RGB color space. You need to supply a color space when you create a CGColor object.
+   10. Creates a CGColor object, supplying the device RGB color space and the RGBA values declared previously. This object specifies the shadow color, which in this case is red with an alpha value of 0.6.
+   11. Sets up a color shadow, supplying the red color you just created. The shadow uses the offset created previously and a blur value of 5, which indicates a soft shadow edge.
+   12. The next two lines of code draw the rectangle on the left side of Figure 7-3 (page 103). You replace these lines with your own drawing code.
+   13. Releases the color object because it is no longer needed.
+   14. Releases the color space object because it is no longer needed.
+   15. Restores the graphics state to what it was prior to setting up the shadows.