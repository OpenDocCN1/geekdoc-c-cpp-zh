
saving activity in the park. You should keep at least the following three tabs, “Ticket Sales”, “Food Sales”, and “Ride Operation”.

For the first two, you should have Buttons that the user can click on to add items to a purchase. On the ticket tab those would include people of different ages, whether they were going to the water park, and various numbers of coolers. For the food purchase there are different types of food and their sizes. You can find food prices on page 81. All purchases should be added to a ListView. There should also be a Button to remove selected items.

On the ride operation tab you need to have a ComboBox for selecting the ride, a ListView with all the possible operator names for the user to select from, a TextField for entering how many people rode in the last period of time, and a Button for submitting the data.

10. For this project you will convert the functionality of the text menu based program in project 5 (p.245) to a GUI. You can decide the exact format of the GUI, but you should have a ListView of the courses of interest with the ability to add and remove entries as well as the ability to edit values for entries. The courses should have at least a course number, name, interest level, and time-slot information associated with them.

When the user chooses to generate schedules, you should show the different schedules in some format and allow the user the ability to select one that they will take. All courses from that selected schedule should be removed from the list of courses of interest. The course of interest information should be saved in a file for use from one run to another.

11. For this project you will extend the work you did for project 6 (p.245) so that there is a GUI. The GUI should include a Table for displaying the statistics from a single game as well as a ListView that shows the different games that are known. A second part of the GUI, perhaps a second tab in a TabbedPane, should have a ListView with all the games and give the user the ability to select multiple options and display average stats for what is selected.

Note that the exact details of how this works will depend significantly on the sport that you have chosen. If your sport does not match this description well, make modifications to get a better fit.

12. You can extend project 6 (p.245) by displaying the information from a box score in a GUI. Depending on the sport and what you want to display, this can be done with a Table or using a complex layout including GridPanel with Labels for the different information. The user should also get a ListView of the different box scores that are available and clicking on an option should display the proper box score. In a separate section of the GUI you should display the average values that you have been calculating in the earlier project.

Additional exercises and projects, along with data files, are available on the book's website.

## Chapter 12
### Graphics

- 12.1 Custom-Drawn Panels .................................... 284
- 12.2 java.awt.Graphics2D .................................... 284
- 12.2.1 Shapes ............................................... 285
- 12.2.2 Settings ............................................. 287
- 12.2.2.1 Paint .............................................. 287
- 12.2.2.2 Stroke ............................................. 290
- 12.2.2.3 Font ............................................... 292
- 12.2.2.4 Clip ............................................... 294
- 12.2.2.5 Transform .......................................... 294
- 12.2.3 Affine Transforms .................................... 294
- 12.3 Images ................................................. 297
- 12.3.1 BufferedImage ........................................ 297
- 12.3.2 Reading and Writing Images ........................... 298
- 12.3.3 Double Buffering ..................................... 298
- 12.3.4 Revisiting TexturePaint .............................. 299
- 12.4 Other Events ........................................... 299
- 12.4.1 Mouse Events ......................................... 301
- 12.4.2 Keyboard Events ...................................... 302
- 12.5 Animation with Timer ................................... 303
- 12.6 Putting it Together .................................... 304
- 12.7 End of Chapter Material ................................ 307
- 12.7.1 Summary of Concepts .................................. 307
- 12.7.2 Exercises ............................................ 309
- 12.7.3 Projects ............................................. 309

Not everything that you might ever want to put into a Graphical User Interface (GUI)
is part of the standard GUI library. They have only added elements that are used fairly
frequently. There are also times when you want to display your own graphics, something
completely unique to your program, in a GUI. In order to do this, you have to be able to
write graphics code.
Scala does not have its own graphics library. This is because the one in Java is quite
complete and works well in a Scala style. The graphics capabilities of Java will be using
are collectively referred to as Java2D because they are the 2-D graphics libraries in Java.
The types that we will use are primarily located in three different packages: java.awt,
java.awt.geom, and java.awt.image.

### 12.1 Custom-Drawn Panels

To add your own graphics to a GUI, you need to create a Panel that draws what you want when it is displayed on the screen. The method for doing this is to make a new Panel and then change the way it is painted to the screen. The Panel type has a method in it called paint, which is passed a single argument of type java.awt.Graphics2D. We want to replace this method in our Panel. The act of changing what a method does is called overriding and we will do it with the override keyword. The syntax for this looks like the following.

```
val panel=new Panel {
  override def paint(g:Graphics2D) {
    // Draw to g
  }
}
```

If you try this in your code make sure that you import java.awt.Graphics2D so that it will know where to find that type.

This panel can then be added to a GUI in the same way that you would add any other panel to a GUI. For this chapter, we will simply make our custom-drawn Panel the entire contents of our Frame.

### 12.2 java.awt.Graphics2D

The main capabilities of the Java2D library are accessed through the Graphics2D class in the java.awt package. This class has a number of different methods that we can break into different groups. We list a few of them here. To see all of them you would need to go to the Java API.

- Draw/Fill Methods
  - draw(s:Shape)
  - drawLine(x1:Int, y1:Int, x2:Int, y2:Int)
  - drawRect(x:Int, y:Int, width:Int, height:Int)
  - drawImage(img:RenderedImage, x:Int, y:Int, obs:ImageObserver)
  - drawImage(img:RenderedImage, x:Int, y:Int, width:Int, height:Int, obs:ImageObserver)
  - drawRenderedImage(img:RenderedImage, trans:AffineTransform)
  - drawString(str:String, x:Int, y:Int)
  - fill(s:Shape)
  - fillRect(x:Int, y:Int, width:Int, height:Int)

- Set Methods
  - setPaint(paint:Paint)
  - setStroke(stroke:Stroke)
  - setTransform(transform:Transform)
  - setFont(font:Font)
  - setClip(clip:Shape)

- Get Methods
  - getPaint:Paint
  - getStroke:Stroke
  - getTransform:Transform
  - getFont:Font
  - getClip:Shape

- Other Methods
  - rotate(theta:Double)
  - rotate(theta:Double, x:Double, y:Double)
  - scale(sx:Double, sy:Double)
  - shear(shx:Double, shy:Double)
  - translate(tx:Double, ty:Double)

The draw and fill methods actually do the drawing. The set methods change how things are drawn while the get methods let us ask about the current settings. The other methods also impact the ways in which things are drawn.

To illustrate how this works we can replace the comment in the paint method with a single line that does the simplest drawing possible.

```
g.fillRect(20,20,200,200)
```

This line draws a rectangle whose top left corner is 20 pixels right of the left edge and 20 pixels down from the top¹. It also has a width and a height of 200 pixels. The result of adding this line is shown in figure 12.1.

¹ The term pixel is short for "picture element". It refers to a single dot in an image. The dots are typically arranged in a grid called a raster. How big these are depends on the resolution of the device you are using.

You could make similar calls to drawLine and drawRect. These methods that you call by passing in coordinates are part of the Java graphics library that predates Java2D. While they are simple to use, they lack flexibility and power.

### 12.2.1 Shapes

The Java2D library added a significant level of abstraction with having a fill method that takes a Shape. This one method is remarkably powerful, but we will only see a little bit of that power in this chapter. In order to use this method or the closely related draw method, we have to be able to create objects of the Shape type. The java.awt.Rectangle type is a Shape. In addition, most of the java.awt.geom package is dedicated to providing you with different types of Shapes. Here are a few of the ones you can choose from and how you would go about making them. If you are going to be using these you probably want to have import java.awt.geom.* in your code.
