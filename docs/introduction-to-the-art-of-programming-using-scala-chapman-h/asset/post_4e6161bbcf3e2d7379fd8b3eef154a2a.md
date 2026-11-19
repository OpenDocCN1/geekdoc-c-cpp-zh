
## Chapter 11

## GUIs

- 11.1 GUI Libraries and History .................... 247
- 11.2 GUI Components .............................. 248
- 11.2.1 Frames and Windows ........................ 248
- 11.2.2 Components ................................ 250
- 11.2.3 Panels and Panes .......................... 251
- 11.2.4 Menus ..................................... 255
- 11.2.5 Tooltips .................................. 258
- 11.3 Basic Interactivity ......................... 258
- 11.3.1 Partial Functions ......................... 258
- 11.3.2 Publishers and Reactors ................... 259
- 11.3.3 Mnemonics ................................. 260
- 11.4 FileChooser ................................. 261
- 11.5 Tables ...................................... 262
- 11.5.1 Table Actions ............................. 264
- 11.5.2 Table Models .............................. 266
- 11.6 Putting it Together ......................... 268
- 11.7 End of Chapter Material ..................... 278
- 11.7.1 Summary of Concepts ....................... 278
- 11.7.2 Self-Directed Study ....................... 279
- 11.7.3 Exercises ................................. 280
- 11.7.4 Projects .................................. 280

So far, all of the programming that we have done has been part of a text interface. The programs print information to a terminal window and to give them input we enter text from the keyboard. These types of programs have their place in computing, but these days very few people actually use such programs. They typically run in the background instead, doing things that people do not see. The programs that you are likely to be working with are more graphical. They open up windows and you can interact with them through mouse clicks as well as typing.

This type of program is called a GUI (Graphical User Interface). In this chapter we will look at how we can write GUIs in Scala and get them to interact with the user.

### 11.1 GUI Libraries and History

There are reasons why we began doing our programming with the console. There are certain complications involved in programming GUIs. Some of that is inherent to the medium. In Scala, some of that is due to history. Scala relies on the underlying virtual machine and the libraries for it to do a lot of the work in a GUI. Scala simply adds things on top when it is possible to improve them in a significant way by doing so. In the implementation of Scala that we are using, this means that there is a dependence on the Java GUI libraries.

When Java was originally released, there was one GUI library called the Abstract Windowing Toolkit, AWT. The AWT library makes direct calls to the operating system or windowing environment for building elements of the GUI. This gave the AWT a significant benefit in speed. However, it also provided a significant limitation. Due to the cross-platform nature of Java, they only included elements in the AWT that were present on virtually all platforms. They are the most fundamental parts of GUI construction like windows, buttons, text boxes, etc. These elements were drawn by the underlying platform and always looked like the underlying platform.

Both the restriction in appearance and the limited number of component types led to the creation of a second GUI library for the Java standard. This second library was called Swing and it was a “pure” Java library. That means that all the code in Swing was written in Java. It uses calls to AWT to make things happen, but does not directly call anything that is not in Java itself. The Swing library includes a lot of different GUI elements that are more powerful and flexible than what was provided in AWT. It also includes the ability to have elements of the GUI rendered in different ways so they do not have to look just like the underlying system. Originally this flexibility came at a significant cost in speed. Over time various optimizations have been made and now Swing runs perfectly fine assuming the programmer does not do anything silly to slow it down.

Scala has its own library that is a wrapper around Swing. It is making calls to Swing and we will call it Swing, but we get to interact with it in a way that is unique to Scala. This makes things simpler and is a big part of the reason that GUIs are included this early in the text.

The way that the various GUI libraries are built on top of one another makes it so that we will be using a little bit from each one. The Scala Swing library is where we will focus most of the time. The types we use for it are in the scala.swing and scala.swing.event packages. Every so often we might have to go back down to the Java Swing libraries which are found in javax.swing and various packages under it. There will even be a need to go down to AWT occasionally. We will be working with a fair number of AWT types in the next chapter. Those will come from the java.awt package and its subpackages.

1 You might wonder about the javax package name. There are several libraries in Java that begin this way. These are libraries that started off as extension packages that were not part of the standard libraries. When they were brought into the standard libraries the original name was kept so as not to break existing code that used them.

### 11.2 GUI Components

The construction of GUIs is very modular. They are constructed by putting together different pieces called Components. The specific types that we use, such as Button, are subtypes of the more general Component type. Subtyping was discussed briefly in section 7.5.3 and will be discussed in more detail in chapter 19.

### 11.2.1 Frames and Windows

To display a GUI we need to start by bringing up a window. There is more than one type of window. The type that we will use as a main window for an application is called a MainFrame.

![](img/ac77fa5629f6b6775571d77945ea990e_283_0.png)

FIGURE 11.1: This is a sample window brought up by a simple script. The window is 500x500 pixels and has the title "First GUI". When you close the window, the script will exit.

Other options include a regular Frame and a Dialog. The advantage of the MainFrame is that it terminates the program when it is closed. The following is a little script that you can run to bring up a window.

```scala
import scala.swing._

val frame=new MainFrame {
  title = "First GUI"
  size = new Dimension(500,500)
}
```

```scala
frame.visible=true
```

When you run this it should pop up a window that looks like figure 11.1. There are quite a few things in this script that are worth describing. We start with an import statement. The underscore is a wild card that tells Scala to import everything in the scala.swing package. We do not have to do that here, but it will be more useful as we go on because we will use a lot of different types from this package.

Below the import we make the Frame and store it in a val named frame. The syntax here can be read in the following way. We are making a new MainFrame object and the curly braces go around stuff that we want to put into this object. Inside the curly braces we are changing some things so that we will not be the defaults used for MainFrame. The first is to set the title. This appears on the top of the window. After that we set the size. The size has type Dimension (technically it is a java.awt.Dimension). In this script we make a new Dimension object with width and height both set to 500.

After the creation of frame, there is a line that sets the visible value in frame to be true. This causes the window to pop up and be visible.²

### 11.2.2 Components

In order to make a GUI do something, we need to add other components into it. There are many different components in the scala.swing package. A partial list is shown here with brief descriptions.

- **Button** - A standard button that you click to make things happen. Create by calling Button(text:String)(action : => Unit).
- **CheckBox** - A labeled box that you can select or de-select. Create with new CheckBox(label:String). Contains selected:Boolean that will tell you if the box is currently selected.
- **ComboBox** - This is a drop-box that allows the user to select from one of several options. Create with new ComboBox(items:Seq[A]). Has an object in it called selection that deals with the current selection. Use selection.index to get the index of the current selection.
- **EditorPane** - A complex text element that displays multiple lines and formatting. Create with new EditorPane(contentType:String, text:String).
- **Label** - A simple, inactive, label. Create with new Label(text:String).
- **ListView** - A display of a list of information that is selectable. Create with new ListView(items:Seq[A]). Has an object called selection in it to deal with making selections on the list. You can use the collection selection.indices to interact with the index values that are selected.
- **PasswordField** - A text field that hides the data input into it. Create with new PasswordField(text:String) if you want to start with a default. Has a member called text:String that will tell you the text that is currently entered.
- **ProgressBar** - A graphical display for progress. Has fields called min:Int, max:Int, and value:Int that are used to control/read the progress display.
- **RadioButton** - A selectable button that can be put in a ButtonGroup so only one can be selected at a time. Has a field called selected:Boolean that will tell you if this currently selected.
- **ScrollBar** - A horizontal or vertical bar intended for scrolling. The ScrollBar has a minimum, maximum, and value, which are all Ints, that let you set or inspect where it is. Few applications will use a ScrollBar directly. The functionality you generally want is part of the ScrollPane described in the next section.
