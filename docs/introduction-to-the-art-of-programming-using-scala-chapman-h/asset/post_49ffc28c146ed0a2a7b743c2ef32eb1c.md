
advance how much space a user will want to give to these elements so SplitPanes are a good choice of GUI component to use for the setup. Having things nested in ScrollPanes will also help the user see things if they get bigger than the space on screen. Here we see code for building such a GUI.

```
class Drawing {
private val drawPanel = new DrawPanel
private val root = new Drawable {}
private var propPanel:Component = null
def propertiesPanel = {
if (propPanel == null) {
val commandField = new TextField()
val commandArea = new TextArea()
commandArea.editable = false
val commandPanel = new BorderPanel {
layout += commandField -> BorderPanel.Position.North
layout += new ScrollPane(commandArea) -> BorderPanel.Position.Center
}
preferredSize = new Dimension(500,200)
}
val tree = new javax.swing.JTree
val drawProps = new GridPanel(1,1)
propPanel = new SplitPane(Orientation.Vertical,
new GridPanel(2,1) {
contents += new ScrollPane(new Component {
override lazy val peer = tree
})
contents += new ScrollPane(drawProps)
}, new SplitPane(Orientation.Horizontal,
new ScrollPane(drawPanel),
commandPanel))
}
propPanel
}
class DrawPanel extends Panel {
preferredSize = new Dimension(500,500)
override def paint(g:Graphics2D) {
g.setPaint(java.awt.Color.white)
g.fillRect(0,0,size.width,size.height)
root.draw(g)
}
}
}
```

There is a SplitPane with a vertical bar at the top of the GUI. On the left side of the bar is a GridPanel with a JTree on the top and an empty GridPanel on the bottom. The JTree will be used to display the hierarchy of Drawables and the empty panel, called drawProps, will display whatever information the selected Drawable requires for settings. On the right side of the top SplitPane is another SplitPane that has a horizontal bar. Above that bar is the drawing in the form of a DrawPanel, and below the bar is a panel that contains a TextField for inputting commands and a TextArea to display the output of those commands. With these three files we can run the DrawingMain as an application and, after adding
![](img/ac77fa5629f6b6775571d77945ea990e_481_0.png)

FIGURE 18.5: This figure shows a screenshot of the basic GUI after one drawing has been added.

one new drawing, it produces the window shown in figure 18.5. As you can see, significant parts of this remain blank. The JTree has some things in it that you can interact with, but they have no relationship to what this program is doing. They are part of the default appearance and will go away later when we put in a proper implementation. The TextField will allow you to type in it, but it will not cause anything to happen. Many of these shortcomings will be fixed in the next chapter.

## 18.7 End of Chapter Material

### 18.7.1 Summary of Concepts

- The software life cycle is the different steps taken in creating a piece of software.
  - The process of figuring out what the program is actually supposed to do is called analysis.
  - Laying out how code is going to be written is called design.
  - Implementation is the actual act of writing the software.
  - After code has been written you have to go through debugging to correct any errors that have been put into the code.
  - After software is released, the continued work on it for enhancements and further bug fixes is maintenance.

- UML stands for Unified Modeling Language and it is a standard for a number of diagram types that are used for the software development process. This chapter introduced two of them.

- The Use-Case Diagram is a style of diagram used during analysis to help consider the ways in which users and other outside entities interact with the software.

- A Class Diagram is a diagram that shows a rough sketch of major code groupings like classes, objects, and traits as well as relationships between them.

- This chapter also introduced a project that will be used through the rest of the book. It also begins the analysis and design of that project.

### 18.7.2 Exercises

- 1. Describe the different phases of the software life cycle.

- 2. Imagine that you are writing software that has to model a car. Draw a UML diagram for how you might break down that problem.

- 3. Draw use-case and class diagrams for a project from the last chapter.

### 18.7.3 Projects

This chapter described a new project that will be followed through the rest of the text and there will be new lines of projects at the end of chapters too. There are several different projects that will be developed through the rest of this book. Information on these different projects and how different projects in each chapter are related to different end projects as well as some sample implementations can be found at the book’s website. The projects in this chapter have you getting started by laying out some initial foundation and gaining some experience with what you are doing. Note that code you write this early is not likely to survive all the way to the end of the book. You are going to learn better ways of doing things and when you do, you will alter the code that you have written here.

- 1. One option has you writing a multiuser, networked text-based game, sometimes called a MUD. If you did the text-based game in the first half of the book then you already have some code you might be able to use for this. For this project at this time, you should make a number of classes to represent things like characters, rooms, and items in the game. Have it so that they can be read in from file and written out to file. Create an object with a main method that you can use to run the game and have a single player walk through the world.

A full MUD implementation will also include computer-controlled characters. At this point only include one type of these. Make it so that character moves randomly around the map as the player executes commands. If the player enters the same room as that character, the description should show them much as it would items in the room.

- 2. Another option for the project is a web spider for data collection and processing. This option can be customized to fit lots of fields. The basic idea of a web spider is that it loads pages and follows links to get to other pages. Search engines like Google® use spiders to find data and index it so that people doing searches can find it. This project will be much more focused so that you do not require an entire farm of servers to make it run.

The idea here is that you are spidering one site or a short list of sites for particular types of files. You might be looking for certain data sets, images, box scores, or anything else that you can find a way to recognize. You might want to have several possibilities. The program will compile that information and then provide useful ways for the user to view it.

For this project option, you can currently build a GUI and think about what data you want to collect and set up some classes to store that information. Pull down one or two files manually (consider using `wget`) and have the GUI do a minimal display of the information from those files.

- 3. You can make a graphical game that is fairly simple, but includes networking so that multiple players can play with or against one another. The possibilities for this are extremely broad and range from puzzle games like Tetris where you have classes for Board and Piece to strategy or RPG games where you have Units and Cities or Characters and Items.

At this time you should put together a GUI and get code up where you can have the player at the computer the application is running on move something around that is visible in the GUI.

- 4. Instead of doing networking, you can make a more complex graphical game that includes computer-controlled players with more significant Artificial Intelligence. The steps at this point will be about the same for this option as for the last one.

- 5. By the end of the semester you will have the ability to parse, evaluate, and manipulate functions. These are critical aspects of graphical mathematical software like Mathematica®. As such, one option you could do is to make a Mathematica-like worksheet program. In the end this program will have the ability to plot functions and do basic symbolic manipulations of those functions. It should also have some programmability in a simple language. All of this will be inside of a GUI.

For now you should build a GUI, make a class for a Worksheet, and see if you can get it to plot some preprogrammed functions.

- 6. Another option you could work on is an image processing program somewhat similar in nature to Photoshop®. The goal is to have the ability to build an image from multiple layers as well as a number of different filters for processing images and some tools for creating images. The result will not be as complex as Photoshop itself, but it will be significantly more complex and functional than Paint.

For now you can write something on the order of Paint. Give it the ability to load and save files as well as a number of different drawing tools for things like lines, rectangles, and similar primitives as well as color selections.

- 7. For the more numerically inclined you might consider the option of simulation workbench. There were some projects early in the book that had you do basic Newtonian mechanics on gravitational systems using the simplest possible integrator we could write. For this option, we will explore other systems and other integration techniques
