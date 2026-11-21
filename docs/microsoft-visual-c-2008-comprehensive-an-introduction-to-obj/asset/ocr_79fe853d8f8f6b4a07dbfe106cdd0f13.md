In the PolygonDemo class in Figure 16-20, the Point array is created, and then the Graphics object is retrieved, a brush is created, and the shaded statement draws the polygon with the brush. Figure 16-21 shows the output—an enclosed star, painted with tiny dots because the brush uses the Percent05 HatchStyle.

![](bbox=[0.61, 0.1, 0.8, 0.28])

# CREATING SIMPLE ANIMATION

After you learn to create shapes and understand how their x- and y-coordinates position them on the screen, you can create animated effects. Animation is the process of displaying slightly altered images, one at a time, to give the illusion of motion. To create simple animation on a Frame in C#, you might draw a shape (or set of shapes) at specific screen coordinates, and then pause execution for a few milliseconds. Then, you can redraw the shape in the Frame’s background color to make it seem to disappear. Next, you can draw the shape in a slightly different position using the original drawing color. The new placement of the shape gives a viewer the illusion that the shape has moved. In the You Do It section at the end of this chapter, you will create a Frame that employs animation.

+   ## TWO TRUTHS AND A LIE: CREATING SHAPES AND SIMPLE ANIMATION
+   1. Methods that draw hollow shapes typically begin with Draw and require a Pen as the first argument.
+   2. Methods that create filled shapes typically begin with Fill and require a Brush as the first argument.
+   3. An arc’s zero-degree position is at the 12 o’clock position; the other 359-degree positions increase as you move clockwise around an imaginary circle.

# ADDING IMAGES TO APPLICATIONS

Multimedia describes the use of sound, images, graphics, and video in computer programs. Most computers sold today are “multimedia ready”—that is, they have CD-RW and DVD drives, audio boards, and video capabilities. C# provides extensive multimedia tools that can add interest and excitement to your applications.