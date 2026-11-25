
Follow these steps to paint with colored shadows:

- 1. Save the graphics state.
- 2. Create a CGColorSpace object to ensure that Quartz interprets the shadow color values correctly.
- 3. Create a CGColor object that specifies the shadow color you want to use.
- 4. Call the function CGContextSetShadowWithColor, passing the appropriate values.
- 5. Perform all the drawing to which you want to apply shadows.
- 6. Restore the graphics state.

The two rectangles in Figure 7-3 are drawn with shadows—one with a colored shadow.

## Figure 7-3 A colored shadow and a gray shadow

![](img/27813df55b86de1947bd9777af9951a0_102_0.png)

The function in Listing 7-1 shows how to set up shadows to draw the rectangles shown in Figure 7-3. A detailed explanation for each numbered line of code appears following the listing.

## Listing 7-1 A function that sets up shadows

```
void MyDrawWithShadows (CGContextRef myContext,
   float wd, float ht)
{
   CGSize   myShadowOffset = CGSizeMake (-15, 20);   // 2
   float    myColorValues[] = {1, 0, 0, .6};         // 3
   CGColorRef myColor;                               // 4
   CGColorSpaceRef myColorSpace;                     // 5

   CGContextSaveGState(myContext);                   // 6

   CGContextSetShadow (myContext, myShadowOffset, 5); // 7
   // Your drawing code here                           // 8
   CGContextSetRGBFillColor (myContext, 0, 1, 0, 1);
   CGContextFillRect (myContext, CGRectMake (wd/3 + 75, ht/2, wd/4, ht/4));

   myColorSpace = CGColorSpaceCreateDeviceRGB ();    // 9
   myColor = CGColorCreate (myColorSpace, myColorValues); // 10
   CGContextSetShadowWithColor (myContext, myShadowOffset, 5, myColor); // 11
   // Your drawing code here                           // 12
   CGContextSetRGBFillColor (myContext, 0, 0, 1, 1);
   CGContextFillRect (myContext, CGRectMake (wd/3-75,ht/2-100,wd/4,ht/4));
   CGColorRelease (myColor); // 13
   CGColorSpaceRelease (myColorSpace); // 14
   CGContextRestoreGState(myContext); // 15
}
```

Here's what the code does:

- 1. Takes three parameters—a graphics context and a width and height to use when constructing the rectangle.
- 2. Declares and creates a CGSize object that contains offset values for the shadow. These values specify a shadow offset 15 units to the left of the object and 20 units above the object.
- 3. Declares an array of color values. This example uses RGBA, but these values won’t take on any meaning until they are passed to Quartz along with a color space, which is necessary for Quartz to interpret the values correctly.
- 4. Declares storage for a color reference.
- 5. Declares storage for a color space reference.
- 6. Saves the current graphics state so that you can restore it later.
- 7. Sets a shadow to have the previously declared offset values and a blur value of 5, which indicates a soft shadow edge. The shadow will appear gray, having an RGBA value of {0, 0, 0, 1/3}.
- 8. The next two lines of code draw the rectangle on the right side of Figure 7-3 (page 103). You replace these lines with your own drawing code.
- 9. Creates a device RGB color space. You need to supply a color space when you create a CGColor object.
- 10. Creates a CGColor object, supplying the device RGB color space and the RGBA values declared previously. This object specifies the shadow color, which in this case is red with an alpha value of 0.6.
- 11. Sets up a color shadow, supplying the red color you just created. The shadow uses the offset created previously and a blur value of 5, which indicates a soft shadow edge.
- 12. The next two lines of code draw the rectangle on the left side of Figure 7-3 (page 103). You replace these lines with your own drawing code.
- 13. Releases the color object because it is no longer needed.
- 14. Releases the color space object because it is no longer needed.
- 15. Restores the graphics state to what it was prior to setting up the shadows.

## Gradients

Quartz provides two opaque data types for creating gradients—CGShadingRef and CGGradientRef. You can use either of these to create axial or radial gradients. A gradient is a fill that varies from one color to another.

An axial gradient (also called a linear gradient) varies along an axis between two defined end points. All points that lie on a line perpendicular to the axis have the same color value.

A radial gradient is a fill that varies radially along an axis between two defined ends, which typically are both circles. Points share the same color value if they lie on the circumference of a circle whose center point falls on the axis. The radius of the circular sections of the gradient are defined by the radii of the end circles; the radius of each intermediate circle varies linearly from one end to the other.

This chapter provides examples of the sorts of linear and radial gradients you can create with Quartz, compares the two approaches you can take to painting gradients, and then shows how to use each opaque data type to create a gradient.

## Axial and Radial Gradient Examples

Quartz functions provide a rich vocabulary for creating gradient effects. This section shows some of the results you can achieve. The axial gradient in Figure 8-1 varies between one endpoint that is a shade of orange and another that is a shade of yellow. In this case, the axis is at a 45 degree angle with respect to the origin.

Figure 8-1 An axial gradient along a 45 degree axis

![](img/27813df55b86de1947bd9777af9951a0_104_0.png)

Quartz also lets you specify colors and locations along an axis to create more complex axial gradients, as shown in Figure 8-2. The color at the starting point is a shade of red and the color at the ending point is a shade of violet. However, there are also five locations on the axis whose color is set to orange, yellow, green, blue, and indigo, respectively. You can think of the result as six sequential linear gradients along the same axis. Although the axis used here is the same as that used in Figure 8-1 (45 degree angle), it doesn't have to be. The angle of the axis is defined by the starting and ending point that you provide.

## Figure 8-2 An axial gradient created with seven locations and colors

![](img/27813df55b86de1947bd9777af9951a0_105_0.png)

Figure 8-3 shows a radial gradient that varies between a small, bright red circle and a larger black one.

## Figure 8-3 A radial gradient that varies between two circles

![](img/27813df55b86de1947bd9777af9951a0_105_1.png)

With Quartz, you are not restricted to creating gradients based on color changes; you can vary only the alpha, or you can vary the alpha along with the other color components. Figure 8-4 shows a gradient whose red, green, and blue components remain constant as the alpha value varies from 1.0 to 0.1.

## Figure 8-4 A radial gradient created by varying only the alpha component

![](img/27813df55b86de1947bd9777af9951a0_106_0.png)

You can position the circles in a radial gradient to create a variety of shapes. If one circle is partially or fully outside the other, Quartz creates a conical surface for circles that have unequal circumferences, and a cylindrical surface for circles that have equal circumferences. A common use of a radial gradient is to create a shaded sphere, as shown in Figure 8-5. In this case, a single point (a circle with a radius of 0) lies within a larger circle.

## Figure 8-5 A radial gradient that varies between a point and a circle

![](img/27813df55b86de1947bd9777af9951a0_106_1.png)

You can create more complex effects by nesting several radial gradients similar to the shape shown in Figure 8-6. The toroidal portion of the shape is created using concentric circles.

## Figure 8-6 Nested radial gradients

![](img/27813df55b86de1947bd9777af9951a0_107_0.png)

## A Comparison of CGShading and CGGradient Objects

With two types of objects available for creating gradients, you might be wondering which one is best to use. This section helps answer that question.

The CGShadingRef opaque data type gives you control over how the color at each point in the gradient is computed. Before you can create a CGShading object, you must create a CGFunction object (CGFunctionRef) that defines a function for computing colors in the gradient. Writing a custom function gives you the freedom to create smooth gradients, such as those shown in Figure 8-1 (page 105), Figure 8-3 (page 106), and Figure 8-5 (page 107) or more unconventional effects, such as that shown in Figure 8-12 (page 120).

When you create a CGShading object, you specify whether it is axial (linear) or radial. Along with the gradient calculation function (encapsulated as a CGFunction object) you also supply a color space, and starting and ending points or radii, depending on whether you draw an axial or radial gradient. At drawing time, you simply pass the CGShading object along with the drawing context to the function CGContextDrawShading. Quartz invokes your gradient calculation function for each point in the gradient.

A CGGradient object is a subset of a CGShading object that’s designed with ease-of-use in mind. The CGGradientRef opaque data type is straightforward to use because Quartz calculates the color at each point in the gradient for you—you don’t supply a gradient calculation function. When you create a gradient object, you provide an array of locations and colors. Quartz calculates a gradient for each set of contiguous locations, using the color you assign to each location as the end points for the gradient. You can set a gradient object to use a single starting and ending location, as shown in Figure 8-1 (page 105), or you can provide a number of points to create an effect similar to what’s shown in Figure 8-2 (page 106). The ability to provide more than two locations is an advantage over using a CGShading object, which is limited to two locations.

When you create a CGGradient object, you simply set up a color space, locations, and a color for each location. When you draw to a context using a gradient object, you specify whether Quartz should draw an axial or radial gradient. At drawing time, you specify starting and ending points or radii, depending on whether you draw an axial or radial gradient, in contrast to CGShading objects, whose geometry is defined at creation time, not at drawing time.

Table 8-1 summarizes the differences between the two opaque data types.
