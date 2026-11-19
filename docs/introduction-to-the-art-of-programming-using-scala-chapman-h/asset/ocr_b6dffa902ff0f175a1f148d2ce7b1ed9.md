```
val img = new BufferedImage(nums.length, 500, BufferedImage.TYPE_INT_ARGB)

val panel = new Panel {
  override def paint(g: Graphics2D) {
    g.drawImage(img, 0, 0, null)
  }
  preferredSize = new Dimension(img.getWidth, img.getHeight)
}
```

```
val frame = new MainFrame {
  title = "Sort Animation"
  contents = panel
  resizable = false
}
```

This creates an Image that has a width of the number of values we have in the Array with a height of 500. It then makes a Panel that draws the Image and has a preferredSize equal to the size of the Image. Lastly, we make a Frame and add the Panel into it. We also use a flag in the Frame that we have not used before to make it so the Frame can not be resized.

With this framework in place, we can define a method that will render an Array of Doubles to the Image. The function should also have the ability to draw two marker lines to help indicate what is happening in a selection sort where we really do not move things very often, but spend a lot more time searching for the smallest element.

```
def renderSort(a: Array[Double], m1: Int = -1, m2: Int = -1) {
  import java.awt._
  val g = image.createGraphics
  g.setPaint(Color.white)
  g.fillRect(0, 0, a.length, 500)
  g.setPaint(Color.red)
  for (i <- 0 until a.length) {
    g.drawLine(i, 500, i, 500 - (a(i) * 400).toInt)
  }
  g.setPaint(Color.black)
  g.drawLine(m1, 0, m1, 50)
  g.setPaint(Color.green)
  g.drawLine(m2, 0, m2, 50)
  panel.repaint()
  Thread.sleep(20)
}
```

Starting from the top, this function takes the Array and two Ints. The Ints, locations for the markers, have default values of -1. This mean that you can call this function and pass only the Array if you do not need the markers, and they will be drawn out of bounds. The first line in the function is a local import of the java.awt package. Local imports are something that Scala allows so that you do not have to pollute the namespace as much importing everything at the top of the file. Instead you can import what you need, when and where you need it.

The middle of the function is basic drawing. It gets the Graphics2D for the Image and clears the Image with white. Then it draws in red, drawing one line for each element of the Array. The lines go from the bottom up and are taller for larger values. After drawing the Array values the markers are drawn in two different colors and the panel is told to repaint.

The last line of this method is something that we have not seen before, but