# # Animation with DrawImage Method

To achieve animation in a Visual C# application, whether it is background scrolling, sprite animation, or other special effects, we use the DrawImage graphics method. In its simplest form, this method draws an Image object at a particular position in a graphics object. Changing and/or moving the image within the graphics object achieves animation. And, multiple images can be moved/changed within the graphics object. There are many overloaded versions of DrawImage. We will look a few of them in this chapter. We encourage you to study the other forms, as you need them.

Before using DrawImage, you need two things: a graphics object to draw to and an image object to draw. The graphics and image objects are declared in the usual manner: Graphics myGraphics; Image myImage;

We create the graphics object (assume myObject is the host object): myGraphics = myObject.CreateGraphics();

The Image object is usually created from a graphics file: myImage = Image.FromFile(FileName);

where FileName is a complete path to the graphics file describing the image to draw. At this point, we can draw myImage in myGraphics.

In its simplest form, the DrawImage method is: myGraphics.DrawImage(myImage, myRectangle);

where myRectangle is a rectangle structure that positions myImage within myGraphics. myRectangle is specified by x the horizontal position, y the vertical position, the width w and height h: myRectangle = new Rectangle(x, y, w, h);

The width and height can be the original image size or scaled up or down. It's your choice.

A picture illustrates what's going on with DrawImage:

![](bbox=[0.31, 0.67, 0.65, 0.9])

Note how the transfer of the rectangular region occurs. Successive bitmap transfers give the impression of motion, or animation. Recall w and h in the graphics object do not have to necessarily match the width