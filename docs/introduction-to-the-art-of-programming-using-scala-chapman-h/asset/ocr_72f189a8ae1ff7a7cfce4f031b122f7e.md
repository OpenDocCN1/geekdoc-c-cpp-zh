```
override def paint(g:Graphics2D) {
if(img == null || img.getWidth() < size.width ||
   img.getHeight() < size.height) {
   img=new BufferedImage(size.width, size.height,
       BufferedImage.TYPE_INT_ARGB)
}
val g2=img.createGraphics
// Draw to g2
g.drawImage(img,0,0,null)
}
```

The first line in the `Panel` creates a new variable to store images. The `BufferedImage` type specification is required here because otherwise Scala will infer a type of `Null`. In the `paint` method, the first thing that happens is a check to see if the image has been created and if it is large enough to cover the `Panel`. If not, a new image is created.

After we are certain that we have an image of sufficient size, the code gets the `Graphics2D` object for drawing to that image and anything that we want to draw is drawn to that image. The last thing to happen in the method is to draw the image to the `Panel` so that it appears on screen.

# 12.3.4 Revisiting TexturePaint

Now that we know about images we can revisit one of the `Paint` types that was discussed earlier, `TexturePaint`. The idea of the `TexturePaint` is to fill in the drawn/filled shape with a specified image that it repeated on a certain grid. When you make a `TexturePaint` you provide it with an image and a rectangle that is referred to as the anchor. The image will appear inside of that rectangle and will be repeated in a tiling pattern around it. To illustrate this, we can enter the following code before setting the color to blue for the ellipse.

```
g.setPaint(new TexturePaint(ImageIO.read(new File("rtImg.png")),
   new Rectangle2D.Double(0,0,200,200))
g.fill(new Ellipse2D.Double(0,200,500,300))
```

This fills in the same ellipse, but does so with a texture of a file that was loaded off disk. The result using this particular file is shown in figure 12.7.

# 12.4 Other Events

The standard components in the Swing library had code in them to publish events that were specific to the way you interacted with them or to make it very easy to provide the actions for those interactions. The `Panel` does not have any standard modes of interaction. The way in which the user interacts with it completely up to you. As such, you have to handle events at a somewhat lower level. We need to listen to the mouse and keyboard actions directly and react to them appropriately.