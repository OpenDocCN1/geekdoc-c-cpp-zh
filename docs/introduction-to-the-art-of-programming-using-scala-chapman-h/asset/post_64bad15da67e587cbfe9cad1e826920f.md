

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

The first line in the `Panel` creates a new variable to store images. The `BufferedImage` type specification is required here because otherwise Scala will infer a type of `Null`. In the `paint` method, the first thing that happens is a check to see if the image has been created and if it is large enough to cover the `Panel`. If not, a new image is created.

After we are certain that we have an image of sufficient size, the code gets the `Graphics2D` object for drawing to that image and anything that we want to draw is drawn to that image. The last thing to happen in the method is to draw the image to the `Panel` so that it appears on screen.

## 12.3.4 Revisiting TexturePaint

Now that we know about images we can revisit one of the `Paint` types that was discussed earlier, `TexturePaint`. The idea of the `TexturePaint` is to fill in the drawn/filled shape with a specified image that it repeated on a certain grid. When you make a `TexturePaint` you provide it with an image and a rectangle that is referred to as the anchor. The image will appear inside of that rectangle and will be repeated in a tiling pattern around it. To illustrate this, we can enter the following code before setting the color to blue for the ellipse.

```
g.setPaint(new TexturePaint(ImageIO.read(new File("rtImg.png")),
   new Rectangle2D.Double(0,0,200,200))
g.fill(new Ellipse2D.Double(0,200,500,300))
```

This fills in the same ellipse, but does so with a texture of a file that was loaded off disk. The result using this particular file is shown in figure 12.7.

## 12.4 Other Events

The standard components in the Swing library had code in them to publish events that were specific to the way you interacted with them or to make it very easy to provide the actions for those interactions. The `Panel` does not have any standard modes of interaction. The way in which the user interacts with it completely up to you. As such, you have to handle events at a somewhat lower level. We need to listen to the mouse and keyboard actions directly and react to them appropriately.

![](img/ac77fa5629f6b6775571d77945ea990e_334_0.png)

FIGURE 12.7: This image displays the use of a TexturePaint. The ellipse is filled with a tiling of an image that is loaded from a disk.

### 12.4.1 Mouse Events

The mouse is often the most natural way to interact with components of a GUI. At first you might think that the only thing you want to respond to with the mouse is the button clicks. However, if you take a minute to think about it you will realize that a lot of programs interact with the mouse in more complex ways than just when you click. There are eight different types of events that the mouse can fire. It is unlikely that you will care about all of them with any single panel, but you might need to handle several of them in order to produce the effect that you want.

These mouse events are available on all Components, even the standard ones that already handle things in their own ways. This allows you to include your own custom behavior. For this reason, all the Components contain an object called mouse. The mouse object, in turn, contains three Publisher objects called clicks, moves, and wheel. Each of these different Publishers will give you information about different things the mouse is doing. You need to listen to the one or ones you produce the events you need. So if you only need to know when the mouse is clicked, you would need to do listenTo(mouse.clicks). If you wanted to know where the mouse was moving or being dragged to, you would add mouse.moves to the list of things you are listening to.

This is a list of the different events in scala.swing.event organized by which of the Publishers produces them.

- MouseEvent - All of the events listed below are all subtypes of MouseEvent.
- mouse.clicks
  - MouseClicked
  - MouseEntered
  - MouseExited
  - MousePressed
  - MouseReleased
- mouse.moves
  - MouseMoved
  - MouseDragged
- mouse.wheel
  - MouseWheelMoved

All of the mouse events contain point, source, and modifiers as members. The point member is a java.awt.Point and it has members in it for x and y. The source is a Component so that you can figure out what in your GUI the mouse is over when the event is produced. The modifiers are stored in an Int and can give you information about which mouse button or buttons are down.

Any time a mouse button goes down, a MousePressed event will fire. When the mouse button goes up, a MouseReleased event will fire. The MouseClicked event only fires if the mouse button goes down and back up without the mouse moving. If the mouse moves while it is down, instead of getting a MouseClicked event, you will get MouseDragged events through the movement.

Inside of the reactions to the event, you will likely change some mutable data that alters what is drawn. This change will not automatically be seen in the drawing, however.

To make it visible you need to tell the Panel that it should redraw itself. To do this, you call the repaint() method of the Panel. This method does not do the drawing, instead it schedules the drawing to be done in the future when the program is not too busy. The exact nature of how this type of thing works will be discussed in chapter 21. For now you only need to know that if you want a Panel to be drawn again you should call repaint()

### 12.4.2 Keyboard Events

You might also want to have your GUI respond to keys being pressed on the keyboard. An example of this might be to have something in your graphic that changes with letters or moves when arrow keys are pressed. The keyboard events are published by the keys object in components. So if you want to have reactions to the keyboard you add listenTo(keys) in the code.

Just like with the mouse, there are several types of different events that can come from the keyboard. All of them fall under the broad heading of KeyEvent.

- KeyEvent
- KeyPressed
- KeyReleased
- KeyTyped

This is simpler than the mouse. There are only four different types of events. The like the mouse, there are separate events for pressed and released. The KeyTyped event is similar to a MouseClicked, but there is not any equivalent to the mouse not moving. In this case, the KeyTyped event only fires when the key is a normal character key. It should also fire with the repeat rate you normally get when a key is held down. So if you want to react to arrow keys or other non-character keystrokes you need to use KeyPressed and KeyReleased.

When you are listening for KeyTyped you can use the char:Char field of the event to find out what character was typed. The KeyPressed and KeyReleased events can not have the key represented by a simple Char because they can handle things that are not normal characters. They have a field called key that has a value specified in the scala.swing.event.Key object. So if you want to check to see if the up arrow key was pressed you could put the following in your code.

```
if(e.key==Key.Up) ...
```

This assumes that the KeyPressed or KeyReleased variable is called e. The Key object has members for all the other keys that you can get on the keyboard as well. For a full list you should check in the API.

If you put in code that listens to the keys Publisher and then add a reaction to handle the events you are interested in, you will likely be quite disappointed when you run the program and nothing happens. Assuming that something is broken, you will probably start putting print statements into the code to try to figure out what is happening. What you will find is that you are not getting any key events at all, despite the fact that you are listening for them and have proper code to react to them. The problem relates to a concept called focus.

The currently selected element in a GUI is said to have focus. Keystrokes only go to that component. To understand this, simply picture a GUI with several text fields in it. When you type, the characters should not go to all the text fields at once. Instead, your typing only appears in one, the one with focus. To get your Panel to receive the key strokes

