
Any combination of these is also an affine transformation.

The AffineTransform is represented by a 3x3 matrix in the computer, the details of which we will generally ignore. Interested readers can look at the Application Programming Interface (API) page for some details or should consider a course in graphics, which should cover the details of matrix transforms for application in both 2-D and 3-D graphics. When you call new AffineTransform() you get an identity transform. This is a transform that does not change anything and is represented by the identity matrix. There are options for passing arguments that will let you build the transformation matrix in whatever manner you desire.

Generally, you do not want to go down to the level of the matrix elements. Normally you want to be able to specify how much of a rotation or translation you want. There are a number of methods that you can call to do exactly this.

- AffineTransform.getRotateInstance(theta:Double)
- AffineTransform.getRotateInstance(theta:Double, anchorx:Double, anchory:Double)
- AffineTransform.getScaleInstance(sx:Double, sy:Double)
- AffineTransform.getShearInstance(shx:Double, shy:Double)
- AffineTransform.getTranslateInstance(tx:Double, ty:Double)

These methods return AffineTransform instances that produce the specified transformations. For the rotations, the angle, theta, should be given in radians.

AffineTransforms can be combined as well. This can be done in a general way with the concatenate(tx:AffineTransform) method. There are also methods to build up more complex transforms.

- rotate(theta:Double)
- rotate(theta:Double, anchorx:Double, anchory:Double)
- scale(sx:Double, sy:Double)
- shear(shx:Double, shy:Double)
- translate(tx:Double, ty:Double)

These methods will alter the transform object, which is mutable, to include this new transform. It should be noted that the Graphics2D object as a whole had nearly identical methods. Calling those methods will apply these changes to the AffineTransform that is being used for drawing.

To illustrate what a transform can do, we will add one line of code into our running example.

```
g.rotate(math.Pi/4)
```

This line should be inserted after the QuadCurve is drawn and before the String is drawn. The result of adding this is shown in figure 12.6. Notice how the orientation of the String has been changed. This version of rotate does the rotation about the origin which is at the top-left corner by default. We turned it through π/4 radians, which is the same as 45 degrees.

![](img/ac77fa5629f6b6775571d77945ea990e_330_0.png)

FIGURE 12.6: This figure shows what happens when we do a rotation before drawing our String.

## 12.3 Images

When we draw with a Graphics2D object, we have to be drawing to something. So far that something has always been a Panel that is displayed on the screen. That is not the only option, however, we can also draw to images. The Image type in Java is very general and flexible, but most of the time we will be using it to represent a raster-based graphic. A raster is a 2-D array of little points called pixels (short for picture element). The term pixel is used rather broadly these days as part of the term megapixel that can describe the resolution of digital cameras or graphical displays.

### 12.3.1 BufferedImage

The java.awt.image.BufferedImage is the primary raster-based image in the Java libraries. To create a blank image you can call new BufferedImage(width:Int, height:Int, imageType:Int). The width and height are measured in pixels. The imageType can be any of a number of different values defined in BufferedImage. For our purposes we will always use BufferedImage.TYPE_INT_ARGB. This type gives you a broad color range and full transparency possibilities by packing alpha, red, green, and blue values into a single Int. You can look in the API for the other types that are available as well as other constructors for BufferedImage, but in this book we will limit ourselves to these possibilities.

```
val img = new BufferedImage(500, 500, BufferedImage.TYPE_INT_ARGB)
```

Once you have an image the next question is what can you do with it. There are quite a few different methods you can call on a BufferedImage. The ones that we find to be most significant are as follows.

- createGraphics:Graphics2D - Returns an object of type Graphics2D that can be used to draw to this image.
- getHeight:Int - Returns the height of the image in pixels.
- getRGB(x:Int, y:Int):Int - Returns a packed ARGB value for the pixel at location (x, y). This is helpful for determining what is at certain locations in the image. This value could be compared to an Int that you pack yourself or a hex literal. However, it can also be compared to the result of the getRGB method in Color.
- getSubimage(x:Int, y:Int, w:Int, h:Int):BufferedImage - Returns a new image that is pulled from a rectangular region of this image.
- getWidth:Int - Returns the width of the image in pixels.
- setRGB(x:Int, y:Int, rgb:Int) - Will set the ARGB value at the specified (x, y) position. You can pack your own ARGB values, use hex, or use the getRGB method in the Color type. So to turn the top-left pixel black you might do this: img.setRGB(0,0,Color.black.getRGB).

The createGraphics method is probably the most significant as it gives you back a Graphics2D object that you can use to draw to the image in the same way that we have been using them to draw to the panel on the screen. The getRGB and setRGB methods can also be very useful when you want to know exactly what is at a pixel or have full control over what color a pixel is drawn as.

Note that an ARGB value of 0 is a completely transparent black. So if you set all the pixels in an image to be 0 the image will be transparent. That way you can draw things on it and not have a background show up around them if you draw that image on top of something else.

### 12.3.2 Reading and Writing Images

In addition to creating blank images, you often want to be able to read images from files. In situations it can also be nice to save back images to a file. Both of these activities can be accomplished easily with the `javax.imageio.ImageIO` type. For reading, there are two methods that are of interest.

- ImageIO.read(input : java.io.File) : BufferedImage
- ImageIO.read(input : java.net.URL) : BufferedImage

The first method should be passed a File object, much like what we have done previously with a Scanner. This will read in an image encoded in a standard format, such as a JPEG, GIF, or PNG, from the specified file.

The second method does basically the same thing, but not from a file. This method will read the image data from a URL so it can be located across the network on another machine. For obvious reasons, the URL class is part of the `java.net` package. You can make a new URL object with `new URL(spec : String)`. The spec should be a URL formatted just as it would be in your browser.

Once you have read in a file, you can draw it with a `Graphics2D` object to include it in what you are displaying on screen. You can also call `createGraphics` to get the `Graphics2D` object that will allow you to draw on this image to edit it in some way. Once you have edited it, you might want to write it back out to a disk. You can do this by calling `ImageIO.write(in : RenderedImage, formatName : String, output : File) : Boolean`. A `BufferedImage` is a type of `RenderedImage`. The `formatName` is a String with the informal name of the format type you want to use for the file. To see all the formats that are supported by your computer and installed software you can run `ImageIO.getFormatNames : Array[String]`.

### 12.3.3 Double Buffering

Even in situations where you are drawing to a panel, it is often advisable to use an image. The technique is called double buffering and it improves performance and reduces flicker in animations. When you draw to the `Graphics2D` object that is passed into the `paint` method, the things that you have drawn are displayed on the screen, one element at a time. Normally it happens so fast that the user never notices. However, if there are a large number of elements in the drawing, or if you are repainting frequently for an animation, this can be visible and can cause flicker in the image. To speed things up and eliminate the flicker you can create an `Image` that is the same size as the `Panel`, do the drawing to the `Image`, then draw that `Image` to the `Panel`. The following code shows what such a `Panel` might look like.

```
val panel = new Panel {
var img : BufferedImage = null
```
